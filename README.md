# RfmultiversBot
import logging
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes
import sqlite3
from datetime import datetime

# Configuration
TELEGRAM_TOKEN = '8100551617:AAFf7wrw0CrrWb4E4fqdIhX8S8HGdfOB2Nk'  # À obtenir auprès de @BotFather
DATABASE_FILE = 'documents.db'    # Fichier de la base de données

# Configuration des logs
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', level=logging.INFO)
logger = logging.getLogger(__name__)

class PDFBot:
    def __init__(self):
        self.init_database()
    
    def init_database(self):
        """Initialise la base de données SQLite"""
        conn = sqlite3.connect(DATABASE_FILE)
        cursor = conn.cursor()
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS documents (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL,
                filename TEXT NOT NULL,
                category TEXT,
                upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        
        # Insertion de documents d'exemple (à supprimer en production)
        cursor.execute("SELECT COUNT(*) FROM documents")
        if cursor.fetchone()[0] == 0:
            sample_docs = [
                ('Cours Python Débutant', 'python_basics.pdf', 'Programmation'),
                ('Guide SQL Avancé', 'sql_advanced.pdf', 'Base de données'),
                ('Tutoriel FastAPI', 'fastapi_tutorial.pdf', 'Web')
            ]
            cursor.executemany('INSERT INTO documents (title, filename, category) VALUES (?, ?, ?)', sample_docs)
        
        conn.commit()
        conn.close()
        logger.info("Base de données initialisée")
    
    async def start(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
        """Gère la commande /start"""
        welcome_text = """
        📚 *Bienvenue sur PDFBot !*
        
        Commandes disponibles :
        /list - Voir tous les documents
        /search - Rechercher un document
        /categories - Voir par catégorie
        /help - Aide
        
        Envoyez-moi le titre d'un document pour le recevoir !
        """
        await update.message.reply_text(welcome_text, parse_mode='Markdown')
    
    async def list_documents(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
        """Affiche la liste des documents avec pagination"""
        conn = sqlite3.connect(DATABASE_FILE)
        cursor = conn.cursor()
        
        # Récupère tous les documents
        cursor.execute("SELECT id, title, category FROM documents ORDER BY title")
        documents = cursor.fetchall()
        conn.close()
        
        if not documents:
            await update.message.reply_text("Aucun document disponible.")
            return
        
        # Crée un clavier inline
        keyboard = []
        for doc_id, title, category in documents:
            button = InlineKeyboardButton(
                f"📄 {title} ({category})",
                callback_data=f"send_{doc_id}"
            )
            keyboard.append([button])
        
        reply_markup = InlineKeyboardMarkup(keyboard)
        await update.message.reply_text(
            "📋 *Documents disponibles :*\nSélectionnez-en un pour le télécharger :",
            reply_markup=reply_markup,
            parse_mode='Markdown'
        )
    
    async def handle_document_request(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
        """Gère la sélection d'un document depuis le clavier inline"""
        query = update.callback_query
        await query.answer()
        
        doc_id = query.data.split('_')[1]  # Récupère l'ID du document
        
        conn = sqlite3.connect(DATABASE_FILE)
        cursor = conn.cursor()
        cursor.execute("SELECT filename, title FROM documents WHERE id = ?", (doc_id,))
        result = cursor.fetchone()
        conn.close()
        
        if result:
            filename, title = result
            file_path = f"./pdfs/{filename}"  # Dossier où sont stockés les PDFs
            
            if os.path.exists(file_path):
                await query.edit_message_text(f"📤 Envoi de *{title}*...", parse_mode='Markdown')
                
                with open(file_path, 'rb') as pdf_file:
                    await context.bot.send_document(
                        chat_id=query.message.chat_id,
                        document=pdf_file,
                        filename=f"{title}.pdf",
                        caption=f"📄 *{title}*\nEnvoyé par PDFBot"
                    )
            else:
                await query.edit_message_text(f"❌ Fichier *{title}* non trouvé sur le serveur.", parse_mode='Markdown')
        else:
            await query.edit_message_text("❌ Document non trouvé.")
    
    async def search_documents(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
        """Recherche des documents par mot-clé"""
        if not context.args:
            await update.message.reply_text("Utilisation : /search <mot-clé>")
            return
        
        keyword = ' '.join(context.args)
        
        conn = sqlite3.connect(DATABASE_FILE)
        cursor = conn.cursor()
        cursor.execute(
            "SELECT id, title, category FROM documents WHERE title LIKE ? OR category LIKE ?",
            (f'%{keyword}%', f'%{keyword}%')
        )
        results = cursor.fetchall()
        conn.close()
        
        if results:
            response = f"🔍 *Résultats pour '{keyword}' :*\n\n"
            keyboard = []
            
            for doc_id, title, category in results:
                response += f"• {title} ({category})\n"
                keyboard.append([InlineKeyboardButton(
                    f"📥 {title}",
                    callback_data=f"send_{doc_id}"
                )])
            
            reply_markup = InlineKeyboardMarkup(keyboard)
            await update.message.reply_text(
                response,
                reply_markup=reply_markup,
                parse_mode='Markdown'
            )
        else:
            await update.message.reply_text(f"❌ Aucun résultat pour '{keyword}'")
    
    async def handle_text(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
        """Gère les messages texte (recherche par titre)"""
        user_text = update.message.text
        
        conn = sqlite3.connect(DATABASE_FILE)
        cursor = conn.cursor()
        cursor.execute(
            "SELECT id, title, category FROM documents WHERE LOWER(title) LIKE LOWER(?)",
            (f'%{user_text}%',)
        )
        results = cursor.fetchall()
        conn.close()
        
        if results:
            if len(results) == 1:
                # Un seul résultat : envoi direct
                doc_id, title, category = results[0]
                file_path = f"./pdfs/{title.replace(' ', '_')}.pdf"
                
                if os.path.exists(file_path):
                    await update.message.reply_text(f"📤 Envoi de *{title}*...", parse_mode='Markdown')
                    with open(file_path, 'rb') as pdf_file:
                        await context.bot.send_document(
                            chat_id=update.message.chat_id,
                            document=pdf_file,
                            caption=f"📄 *{title}* ({category})"
                        )
                else:
                    await update.message.reply_text(f"❌ Fichier non trouvé pour *{title}*", parse_mode='Markdown')
            else:
                # Plusieurs résultats : affiche une liste
                response = "🔍 *Plusieurs documents trouvés :*\n\n"
                keyboard = []
                
                for doc_id, title, category in results:
                    response += f"• {title} ({category})\n"
                    keyboard.append([InlineKeyboardButton(
                        f"📥 {title}",
                        callback_data=f"send_{doc_id}"
                    )])
                
                reply_markup = InlineKeyboardMarkup(keyboard)
                await update.message.reply_text(
                    response,
                    reply_markup=reply_markup,
                    parse_mode='Markdown'
                )
        else:
            await update.message.reply_text(
                "❌ Document non trouvé.\n"
                "Utilisez /list pour voir tous les documents disponibles."
            )

def main():
    """Lance le bot"""
    # Crée l'application
    application = Application.builder().token(TELEGRAM_TOKEN).build()
    
    # Initialise la base de données
    bot = PDFBot()
    
    # Ajoute les handlers
    application.add_handler(CommandHandler("start", bot.start))
    application.add_handler(CommandHandler("list", bot.list_documents))
    application.add_handler(CommandHandler("search", bot.search_documents))
    application.add_handler(CallbackQueryHandler(bot.handle_document_request, pattern='^send_'))
    application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, bot.handle_text))
    
    # Démarre le bot
    logger.info("Bot démarré...")
    application.run_polling()

if __name__ == '__main__':
    main()
