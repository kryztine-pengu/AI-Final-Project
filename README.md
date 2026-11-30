# School Canteen Pre-Order (HTML + CSS + JS, no database)
Requires Node.js 16+. No npm install needed.

    node server.js            # http://localhost:3000
    STAFF_PIN=8842 PORT=8080 node server.js

- Students/faculty: Menu (pick quantity, stock shown) -> Add to cart -> Place order -> Receipt -> "My order" to track.
- Staff: "Staff" tab, enter PIN. Advance orders, cancel, edit stock, hide items, add new dishes. Customers type any pickup time within canteen hours (OPEN/CLOSE in server.js).
- Data lives in memory: restarting the server clears orders (resets daily at midnight).

Staff tab: add/remove dishes, category buttons + search, orders split into New / Ongoing / Finished with AM/PM filter, and 'Edit order' for open orders.
Payment: customers pick Cash or GCash; both are paid at the counter.
