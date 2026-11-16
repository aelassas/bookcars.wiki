### Supplier Contract Management

Each supplier can upload a contract (PDF document) for each language supported by the platform:

- **English** (default)
- **French**
- **Spanish**
- **German**
- **Portuguese**
- **Italian**
- **Chinese (Simplified)**
- **Japanese**

When a customer completes a checkout, the system automatically emails the supplier's contract in the customer's preferred language.

#### Language Fallback Logic
- If no contract is uploaded for the customer's language, the system falls back to the **English** contract.
- If no English contract is available (or no contracts have been uploaded at all), no contract is sent.

#### Managing Contracts
Suppliers and admins can manage contracts at any time from the **Supplier's Page** in the **Admin Dashboard**:
- **Add Contract**: Upload a PDF contract for a supported language.
- **Update Contract**: Replace an existing contract with a revised PDF.
- **Delete Contract**: Remove a previously uploaded contract for a specific language.