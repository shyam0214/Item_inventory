# 🎯 Inventory Order Flow Management — Task (API creation with order item status logics)

# 🎯 Project Overview

* The project is a rental management system consisting of separate user and admin panels. Admins are responsible for adding inventories, each identified with a unique barcode, which are displayed to users as artworks. Users can create multiple orders with defined pickup and return dates, and add inventories to these orders similar to a cart functionality, ensuring no duplicate inventories exist within the same order. Once users finalize their selections, they can request a hold for that order. The system allows a maximum of three hold requests for the same inventory across conflicting dates; any further requests mark the inventory as unavailable. Admins then review and confirm orders based on a first-come, first-served approach. When an order is confirmed, all inventories under that order become unavailable to other users until the order’s return date.  
    
* After a user requests a hold on an order, the admin reviews and approves the items individually. Only items with hold-request statuses can be approved: on-hold-request items become on-hold, second-hold-request items become second-hold, and third-hold-request items become third-hold. Items with any other status are not eligible for approval.


⚙️ Key Features / API Endpoints
1. /request-hold

Triggered when a user requests a hold for an order.

Checks for conflicting orders (overlapping pickup-return dates).

Supports up to 3 hold requests per inventory:

on-hold-request → on-hold

second-hold-request → second-hold

third-hold-request → third-hold

If more than 3 requests → inventory marked as unavailable.

2. /remove-order-item

Removes an item from an existing order.

Automatically recalculates inventory and order statuses for other conflicting orders.

Restores item availability when applicable.

3. /update-order

Updates pickup or return dates.

Prevents updates if there are conflicts with confirmed orders.

Revalidates item status after date modification.

4. /confirm-order

Admin API to confirm an order.

Validates:

No conflicts with other confirmed orders.

All items are in a valid hold state.

Once confirmed, inventories are locked until return date.


## 🛠️ Project Setup

### **Prerequisites**
- **Node.js**: Version 18.x or higher (recommended: 18.17.0+)
- **npm**: Version 9.x or higher
- **Git**: For version control

### **Getting Started**

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm start
   ```

3. **Build for Production**
   ```bash
   npm run build
   ```
---

### **Project Structure**
```
node-practical/
├── src/
│   ├── controllers/      # Contains folders for logical part of each module
│   └── helper/           # Contains logic for add order item status flow
│   ├── json-data/        # Contains sample data of order, order item, user, inventory
│   └── routes/           # Contains route of all module
│   └── schemas/          # Contains schema of all module
├── index.js             # Main starting point
├── package.json         # Dependencies and scripts
```

### **Available Scripts**
- `npm start` - Start development server  
---
