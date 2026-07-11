# Database Schema (IBM Cloudant)

NutriPilot uses IBM Cloudant, a NoSQL database. Data is organized into collections (databases).

## 1. Users Collection
```json
{
  "_id": "user:123",
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30,
  "gender": "male",
  "weight": 80,
  "height": 180,
  "goal": "weight_loss",
  "created_at": "2026-07-11T12:00:00Z"
}
```

## 2. Meals Collection
```json
{
  "_id": "meal:456",
  "user_id": "user:123",
  "name": "Chicken Salad",
  "calories": 350,
  "protein": 30,
  "carbs": 10,
  "fats": 15,
  "timestamp": "2026-07-11T13:00:00Z"
}
```

## 3. Nutrition History
```json
{
  "_id": "history:789",
  "user_id": "user:123",
  "date": "2026-07-11",
  "total_calories": 1800,
  "total_water": 2500,
  "bmi": 24.7
}
```

## 4. Chat History
```json
{
  "_id": "chat:101",
  "user_id": "user:123",
  "messages": [
    {"role": "user", "content": "What should I eat for dinner?"},
    {"role": "assistant", "content": "I recommend a grilled salmon with quinoa..."}
  ]
}
```
