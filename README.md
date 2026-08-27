# ?? AI Gmail Spam Classifier & Auto-Responder

An end-to-end Machine Learning pipeline integrated with Google Cloud's Gmail API. It automatically triages incoming unread emails, classifies them as spam or legitimate (ham) using NLP, and executes contextual auto-replies.

## ?? Features
- **NLP Text Classification:** TF-IDF feature extraction combined with Random Forest Classifier.
- **Model Serialization:** Reusable artifact persistence via Joblib.
- **Gmail API Integration:** Secure OAuth 2.0 flow to interact with user inboxes.
- **Safety Filters:** Built-in loop prevention to bypass marketing newsletters and a dry-run simulation mode.

## ?? Project Structure
- email_classifier.ipynb: Core notebook containing data processing, model training, and bot execution.
- data.csv: Training dataset for text classification.
- .gitignore: Prevents sensitive API tokens and credentials from leaking.

## ?? Setup & Installation
1. Clone the repository:
   \\\ash
   git clone https://github.com/KrishnaSahani3/gmail-ai-classifier.git
   \\\
2. Install dependencies:
   \\\ash
   pip install pandas scikit-learn joblib google-auth google-auth-oauthlib google-auth-httplib2 google-api-python-client
   \\\
3. Add your \credentials.json\ from Google Cloud Console in the root directory.
4. Run the notebook to train the model and start the auto-responder bot.
