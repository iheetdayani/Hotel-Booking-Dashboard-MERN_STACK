Hotel Booking Management Dashboard
A one-page hotel booking dashboard built with the MERN stack. The
application retrieves booking records and displays booking details,
calculated charges, and total revenue.

Created: 13 November 2026
Context: Developed during college practical examinations.
Features
- Fetch and display hotel booking records from the backend API.
- Show total number of bookings.
- Calculate room charges based on room rate and number of days.
- Calculate extra-guest service charges.
- Include food bills in booking calculations.
- Calculate percentage-based discounts.
- Calculate 12% GST on the discounted subtotal.
- Calculate the final bill for each booking.
- Display total revenue after discount and GST.
- Refresh booking data using the Refresh Data button.
- Show booking details in a responsive table.
Tech Stack
- MongoDB -- database
- Express.js -- backend framework
- React.js -- frontend library
- Node.js -- JavaScript runtime
- Bootstrap -- UI styling
- Axios -- API requests (if used by the project service)
Billing Calculations
The dashboard uses the following calculations:

  Calculation       Formula
  Room Charge       days × roomRate
Extra Guests      guests > 2 ? guests - 2 : 0
Service Charge    Extra Guests × days × ₹300
Subtotal          Room Charge + foodBill + Service Charge
Discount Amount   Subtotal × discount / 100
GST               (Subtotal - Discount Amount) × 12 / 100
Final Bill        Subtotal - Discount Amount + GST
Total Revenue     Sum of all booking final bills
Dashboard Information
The dashboard displays:
- Total bookings
- Total bill amount across all bookings
- Customer name
- Room type
- Number of days
- Number of guests
- Room rate
- Food bill
- Discount percentage
- Room charge
- Service charge
- Subtotal
- Discount amount
- GST
- Final bill
