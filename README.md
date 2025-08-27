Saber - Encrypted Messaging App
Saber is a web-based, end-to-end encrypted messaging application. It allows users to securely chat with others by leveraging public-key cryptography to ensure all messages are private and tamper-proof. The app requires no traditional login, using a simple username to generate and manage cryptographic keys.

Key Features
End-to-End Encryption: Messages are encrypted on the sender's device and can only be decrypted by the recipient's private key.

Decentralized User Management: User profiles and public keys are stored in a Firebase Firestore database, but private keys are stored locally on the user's browser.

Real-time Communication: Utilizes Firestore's real-time listeners to instantly update chat conversations and contact lists.

Simple Setup: Get started by simply entering a username to generate a secure key pair.

How to Run
This application is a single HTML file and does not require a complex build process or server.

Save the file: Copy the entire code content into a new file and save it as saber.html.

Open in a browser: Open the saber.html file in any modern web browser (like Chrome, Firefox, or Safari).

The application will automatically connect to the Firebase database, guide you through the registration process, and then enable you to send and receive messages.

Technologies Used
HTML: The core structure of the web page.

CSS (Tailwind CSS): Used for all the styling and layout.

JavaScript: The main logic of the application, including user interface management and data handling.

Firebase Firestore: A NoSQL database used to store user profiles, public keys, and encrypted messages.

Web Crypto API: The browser's native API used for generating cryptographic key pairs and performing encryption/decryption operations.
