# jobworkinvoicingapp
JobWork Invoicing App: Simple OCR-based challan processing with automatic language translation
# JobWork Invoicing App

JobWork Invoicing App simplifies your invoicing and challan management by combining powerful OCR text extraction with automatic language translation. Upload challan images to extract text from any language, translate it into your preferred language, and manage your records effortlessly. Perfect for businesses and freelancers dealing with multilingual documents.

## Features

- OCR extraction of text from challan images using Google Cloud Vision API.
- Automatic translation of extracted text into your chosen language with Google Cloud Translation API.
- Secure storage of original and translated text in Firebase Firestore.
- Scalable cloud architecture with Firebase Cloud Functions and Storage.
- Easy integration for seamless invoicing workflows.

## Getting Started

### Prerequisites

   - Node.js and npm
   - Firebase CLI
   - A Firebase project with Firestore, Storage, Vision API, and Translation API enabled

### Installation

1. Clone this repository:

     git clone https://github.com/siddheshjain-cloud/jobworkinvoicingapp.git

2. **Navigate to functions folder and install dependencies:**

    cd jobworkinvoicingapp/functions
    npm install

3. **Login to Firebase CLI and select your Firebase project:**

    firebase login
    firebase use --add

4. **Deploy Cloud Functions to Firebase:**

    firebase deploy --only functions

---

## Usage

- Send a POST request (e.g., using Postman or your frontend) with challan image as a base64-encoded string.
- The backend extracts and translates text, then stores results in Firestore.
- Access your translated documents easily from Firebase Firestore.
- Allow users to select source and target languages for translation via your app UI.
- Example JSON request body:

{
"customerId": "testCustomer",
"challanNo": "testChallan001",
"imageBase64": "BASE64_ENCODED_IMAGE_STRING",
"sourceLanguageCode": "hi",
"targetLanguageCode": "en"
}

---

## Contributing

Contributions are welcome! Please fork the repository and create pull requests for improvements or bug fixes. Open issues to report problems or request features.
Please follow consistent coding style and write clear commit messages.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Contact

For questions or support, please contact:

**Siddhesh Jain**  
Email: siddheshjain@gmail.com  
GitHub: [siddheshjain-cloud](https://github.com/siddheshjain-cloud)

---

_Last updated: 25 August 2025_



