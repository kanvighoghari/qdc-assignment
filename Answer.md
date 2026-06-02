# Answers
## 1.
Your answer to question 1 here.
The current ORDERS array in OrdersService is suitable only for a demo. In production, I would use a database such as MongoDB and create a repository layer for data access. This would allow persistent storage, better scalability, and support for concurrent users.

## 2.
Your answer to question 2 here.
Returning either an Order or { error: string } is simple but creates inconsistent responses. In a real API, I would use NestJS exceptions like NotFoundException and return proper HTTP status codes such as 404 Not Found.

## 3.
Your answer to question 3 here.
Instead of calling fetch directly in App.tsx, I would move API calls into a separate service layer. For larger dashboards, I would use React Query for caching, loading states, pagination, and easier data management.

## 4.
Your answer to question 4 here.
The current model is missing fields such as customer contact details, payment status, delivery information, due dates, garment type, and special instructions. Adding these fields would better support real laundry operations.

## 5.
Your answer to question 5 here.
AI-generated code may contain bugs, poor error handling, or missed edge cases. Before production, I would review the code, write tests, validate inputs, and verify that the implementation works correctly under different scenarios.

## 6.
Your answer to question 6 here.
For real-time updates, I would use WebSockets so clients receive status changes instantly. Polling is another option, but it is less efficient because it repeatedly sends requests even when no data has changed.