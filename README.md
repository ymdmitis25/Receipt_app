# Єдина інформаційна система зберігання та аналітики електронних чеків

Single-page web application for importing, validating, and analyzing electronic receipts.

## Features
- **Easy Import**: Upload receipts in JSON format.
- **Automatic Validation**: Verifies that the receipt total matches the sum of all items.
- **Smart Categorization**: Automatically groups items into categories (Food, Drinks, Household, Pharmacy, etc.) based on keywords.
- **Analytics**: Visualizes expenses with an interactive pie chart.
- **Privacy Focused**: All data is processed locally in your browser; nothing is uploaded to a server.

## How to Use
1. Open the [.html](cci:7://file:///Users/admin/.gemini/antigravity/scratch/receipts_project/receipts_app.html:0:0-0:0) file in any modern web browser.
2. Click "Завантажити JSON" or drag and drop your receipt file.
3. View the added receipt in the list and check the analytics chart.

## JSON Format Example
```json
{
  "store": "АТБ-Маркет",
  "datetime": "2024-12-05T10:15:00",
  "items": [
    {
      "name": "Молоко",
      "price": 35.50,
      "quantity": 1
    }
  ],
  "total": 35.50
}