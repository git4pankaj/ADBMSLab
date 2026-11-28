# MongoDB Student Database Management

## 📌 Project Overview

This project demonstrates basic MongoDB database operations using a Student Management Database. It focuses on creating databases and collections, inserting student records, retrieving documents, filtering data, updating and deleting records, sorting, and performing aggregation operations.

The project uses MongoDB Shell (mongosh) for executing commands and MongoDB Compass for graphical database management and verification.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| MongoDB | NoSQL document database |
| MongoDB Shell (mongosh) | Executing database commands |
| MongoDB Compass | GUI for database management |
| Windows PowerShell | Launching MongoDB Shell |
| BSON / JSON | Document-based data representation |

## 📚 Database Structure

**Database:** `CollegeDB`

**Collection:** `Students`

Each student document contains:

- `rollNo` – Student roll number
- `name` – Student name
- `age` – Student age
- `course` – Course name
- `semester` – Current semester
- `marks` – Student marks
- `city` – City name

## 💻 MongoDB Commands Used

| Command | Description |
|---|---|
| `mongosh` | Opens MongoDB Shell. |
| `use CollegeDB` | Creates or switches to the CollegeDB database. |
| `db.createCollection("Students")` | Creates the Students collection. |
| `insertMany()` | Inserts multiple student documents. |
| `find()` | Retrieves documents from a collection. |
| `find({city: "Jaipur"})` | Filters students by city. |
| `find({name: "Priya Verma"})` | Searches for a student by name. |
| `find({rollNo: 105})` | Retrieves a student using roll number. |
| `$gt` | Selects documents where a value is greater than a specified value. |
| `sort({marks: -1})` | Sorts student records by marks in descending order. |
| `updateOne()` | Updates a single matching document. |
| `$set` | Modifies the specified document fields. |
| `deleteOne()` | Deletes a single matching document. |
| `aggregate()` | Performs data processing and analysis. |
| `$group` | Groups documents for aggregation. |
| `$avg` | Calculates the average of numerical values. |

## ⚡ Sample Queries

**1. Retrieve all students**
```javascript
db.Students.find()
```

**2. Find students scoring above 80**
```javascript
db.Students.find({marks: {$gt: 80}})
```

**3. Sort students by marks**
```javascript
db.Students.find().sort({marks: -1})
```

**4. Update student marks**
```javascript
db.Students.updateOne(
    {rollNo: 103},
    {$set: {marks: 82}}
)
```

**5. Delete a student record**
```javascript
db.Students.deleteOne({rollNo: 110})
```

**6. Calculate average marks**
```javascript
db.Students.aggregate([
    {
        $group: {
            _id: null,
            averageMarks: {$avg: "$marks"}
        }
    }
])
```

## 📊 Operations Performed

- Database and collection creation
- Insertion of multiple student records
- Retrieving all student documents
- Searching records using specific fields
- Filtering using comparison operators
- Sorting records in descending order
- Updating existing student information
- Deleting selected student records
- Calculating average marks using aggregation
- Database verification through MongoDB Compass

## 🎯 Learning Outcomes

- Understanding NoSQL database concepts.
- Working with MongoDB Shell.
- Performing CRUD operations.
- Applying filtering and sorting techniques.
- Understanding MongoDB aggregation pipelines.
- Managing databases through MongoDB Compass.

## 👨‍💻 Author

Created as part of a MongoDB practical assignment to gain hands-on experience with NoSQL database management.