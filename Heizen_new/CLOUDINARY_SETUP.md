# Cloudinary Setup Guide

To enable image uploads for user complaints, you need to configure Cloudinary.

## 1. Create a Cloudinary Account
If you don't have one, sign up for free at [cloudinary.com](https://cloudinary.com/).

## 2. Get Your Credentials
1.  Log in to your Cloudinary Console.
2.  Go to the **Dashboard**.
3.  Look for the **"Product Environment Credentials"** section.
4.  You will see:
    *   **Cloud Name**
    *   **API Key**
    *   **API Secret**

## 3. Configure Your Project
1.  In your project folder (`Heizen_new`), look for a file named `.env`.
    *   *If it doesn't exist, create a new file named `.env`.*
2.  Open `.env` in a text editor.
3.  Add your credentials in the following format (replace the placeholders with your actual values):

```env
CLOUD_NAME=your_actual_cloud_name
API_KEY=your_actual_api_key
API_SECRET=your_actual_api_secret
```

**Important**: Do not use quotes or spaces around the values.

## 4. Verify
1.  Restart your server:
    ```bash
    Ctrl+C
    node index.js
    ```
2.  Go to the "Post Complaint" page and try uploading an image.

## Troubleshooting
*   If you see "Error uploading to Cloudinary", double-check your API Key and Secret in the `.env` file.
*   Ensure you saved the `.env` file.
