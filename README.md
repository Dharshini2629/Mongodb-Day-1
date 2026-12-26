# FleetGo – MongoDB Practical Assignment

## Database Information

- **Database Name:** `fleetgo_rental`
- **Collection Name:** `vehicles`
- **Total Documents:** 10
- **Tool Used:** MongoDB Shell (`mongosh`)

---

## Table of Contents

- [Section A – Database Creation and Insertion](#section-a--database-creation-and-insertion) (Q1–Q4)
- [Section B – CRUD Read Operations and Filters](#section-b--crud-read-operations-and-filters) (Q5–Q13)
- [Section C – Embedded Documents and Arrays](#section-c--embedded-documents-and-arrays) (Q14–Q20)
- [Section D – Projection, Sorting, Limit, and Skip](#section-d--projection-sorting-limit-and-skip) (Q21–Q26)
- [Section E – Update, Replacement, and Upsert (15 marks)](#section-e--update-replacement-and-upsert-15-marks) (Q27–Q32)
- [Section F – Deletion and Evidence (10 marks)](#section-f--deletion-and-evidence-10-marks) (Q33–Q35)

---

# Section A – Database Creation and Insertion

## Q1. Connect to MongoDB, select the database, create the collection, and display collections.

### 1. Display all databases

**Query:**

```javascript
show dbs
```

**Output:**

```text
SmartShop        40.00 KiB
admin            40.00 KiB
ai-planner      308.00 KiB
bookmyshow        1.60 MiB
clause_diff       8.00 KiB
config           72.00 KiB
docscan         480.00 KiB
fleetgo_rental   68.00 KiB
foodapp          44.00 KiB
gov_schemes_db   72.00 KiB
interview_prep   84.00 KiB
kubemind          3.07 MiB
local           556.00 KiB
oncoscan        296.00 KiB
smartcart        68.00 KiB
speakup         136.00 KiB
test              8.00 KiB
whatsapp          3.45 MiB
```

### 2. Select the `fleetgo_rental` database

**Query:**

```javascript
use fleetgo_rental
```

**Output:**

```text
switched to db fleetgo_rental
```

### 3. Create the `vehicles` collection

**Query:**

```javascript
db.createCollection("vehicles")
```

**Output:**

```javascript
{ ok: 1 }
```

### 4. Display collections

**Query:**

```javascript
show collections
```

**Output:**

```text
vehicles
```

## Q2. Insert V101 using a single-document operation.

**Query:**

```javascript
db.vehicles.insertOne({
  vehicleId: "V101",
  name: "Swift",
  category: "Hatchback",
  dailyRate: 1400,
  availableUnits: 6,
  active: true,
  branch: { code: "CHN-01", city: "Chennai" },
  specifications: { seats: 5, fuel: "Petrol", transmission: "Manual" },
  tags: ["budget", "city"],
  pickupSlots: [
    { shift: "Morning", units: 4 },
    { shift: "Evening", units: 2 }
  ],
  insuranceIncluded: true,
  createdAt: ISODate("2026-12-01T00:00:00Z")
})
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: ObjectId('6b2f39b8a6c89a5668cebea4')
}
```

## Q3. Insert V102 to V110 using a multiple-document operation.

**Query:**

```javascript
db.vehicles.insertMany([
  {
    vehicleId: "V102", name: "Baleno", category: "Hatchback",
    dailyRate: 1600, availableUnits: 4, active: true,
    branch: { code: "CBE-01", city: "Coimbatore" },
    specifications: { seats: 5, fuel: "Petrol", transmission: "Automatic" },
    tags: ["budget", "city"],
    pickupSlots: [{ shift: "Morning", units: 0 }, { shift: "Evening", units: 4 }],
    insuranceIncluded: true,
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V103", name: "City", category: "Sedan",
    dailyRate: 2200, availableUnits: 3, active: true,
    branch: { code: "CHN-01", city: "Chennai" },
    specifications: { seats: 5, fuel: "Petrol", transmission: "Manual" },
    tags: ["business", "city"],
    pickupSlots: [{ shift: "Morning", units: 2 }, { shift: "Evening", units: 1 }],
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V104", name: "Verna", category: "Sedan",
    dailyRate: 2400, availableUnits: 0, active: false,
    branch: { code: "BLR-01", city: "Bengaluru" },
    specifications: { seats: 5, fuel: "Petrol", transmission: "Automatic" },
    tags: ["business", "premium"],
    pickupSlots: [{ shift: "Morning", units: 0 }, { shift: "Evening", units: 0 }],
    insuranceIncluded: false,
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V105", name: "Creta", category: "SUV",
    dailyRate: 2800, availableUnits: 5, active: true,
    branch: { code: "CBE-01", city: "Coimbatore" },
    specifications: { seats: 5, fuel: "Diesel", transmission: "Automatic" },
    tags: ["family", "premium"],
    pickupSlots: [{ shift: "Morning", units: 3 }, { shift: "Evening", units: 2 }],
    insuranceIncluded: true,
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V106", name: "Seltos", category: "SUV",
    dailyRate: 2800, availableUnits: 2, active: true,
    branch: { code: "CHN-01", city: "Chennai" },
    specifications: { seats: 5, fuel: "Diesel", transmission: "Manual" },
    tags: ["family", "business"],
    pickupSlots: [{ shift: "Morning", units: 0 }, { shift: "Evening", units: 2 }],
    insuranceIncluded: true,
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V107", name: "Innova", category: "Van",
    dailyRate: 3800, availableUnits: 4, active: true,
    branch: { code: "BLR-01", city: "Bengaluru" },
    specifications: { seats: 7, fuel: "Diesel", transmission: "Automatic" },
    tags: ["family", "airport"],
    pickupSlots: [{ shift: "Morning", units: 2 }, { shift: "Evening", units: 2 }],
    insuranceIncluded: true,
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V108", name: "Ertiga", category: "Van",
    dailyRate: 2600, availableUnits: 1, active: true,
    branch: { code: "CBE-01", city: "Coimbatore" },
    specifications: { seats: 7, fuel: "Petrol", transmission: "Manual" },
    tags: ["family", "budget"],
    pickupSlots: [{ shift: "Morning", units: 1 }, { shift: "Evening", units: 0 }],
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V109", name: "Nexon EV", category: "SUV",
    dailyRate: 3000, availableUnits: 3, active: true,
    branch: { code: "BLR-01", city: "Bengaluru" },
    specifications: { seats: 5, fuel: "Electric", transmission: "Automatic" },
    tags: ["eco", "premium"],
    pickupSlots: [{ shift: "Morning", units: 2 }, { shift: "Evening", units: 1 }],
    insuranceIncluded: true,
    createdAt: ISODate("2026-12-01T00:00:00Z")
  },
  {
    vehicleId: "V110", name: "Tiago EV", category: "Hatchback",
    dailyRate: 1800, availableUnits: 0, active: false,
    branch: { code: "CHN-01", city: "Chennai" },
    specifications: { seats: 5, fuel: "Electric", transmission: "Automatic" },
    tags: ["eco", "budget"],
    pickupSlots: [{ shift: "Morning", units: 0 }, { shift: "Evening", units: 0 }],
    createdAt: ISODate("2026-12-01T00:00:00Z")
  }
])
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6b2f39cda6c89a5668cebea5'),
    '1': ObjectId('6b2f39cda6c89a5668cebea6'),
    '2': ObjectId('6b2f39cda6c89a5668cebea7'),
    '3': ObjectId('6b2f39cda6c89a5668cebea8'),
    '4': ObjectId('6b2f39cda6c89a5668cebea9'),
    '5': ObjectId('6b2f39cda6c89a5668cebeaa'),
    '6': ObjectId('6b2f39cda6c89a5668cebeab'),
    '7': ObjectId('6b2f39cda6c89a5668cebeac'),
    '8': ObjectId('6b2f39cda6c89a5668cebead')
  }
}
```

## Q4. Display all documents, count them, and retrieve V105.

### 1. Display all documents

**Query:**

```javascript
db.vehicles.find()
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Display all documents (formatted with `pretty()`)

**Query:**

```javascript
db.vehicles.find().pretty()
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 3. Count all documents

**Query:**

```javascript
db.vehicles.countDocuments()
```

**Output:**

```text
18
```

### 4. Retrieve `V105`

**Query:**

```javascript
db.vehicles.findOne({ vehicleId: "V105" })
```

**Output:**

```javascript
{
  _id: ObjectId('6b2d12a3d6202874edcebea8'),
  vehicleId: 'V105',
  name: 'Creta',
  category: 'SUV',
  dailyRate: 2800,
  availableUnits: 5,
  active: true,
  branch: { code: 'CBE-01', city: 'Coimbatore' },
  specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
  tags: [ 'family', 'premium' ],
  pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
  insuranceIncluded: true,
  createdAt: ISODate('2026-12-01T00:00:00.000Z')
}
```

---

# Section B – CRUD Read Operations and Filters

## Q5. Find vehicles in the SUV category and vehicles not in the SUV category.

### 1. Vehicles in the `SUV` category

**Query:**

```javascript
db.vehicles.find({ category: { $eq: "SUV" } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Vehicles not in the `SUV` category

**Query:**

```javascript
db.vehicles.find({ category: { $ne: "SUV" } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]

```

## Q6. Find vehicles with a daily rate greater than ₹2,400 and greater than or equal to ₹2,800.

### 1. Vehicles with `dailyRate` greater than ₹2,400

**Query:**

```javascript
db.vehicles.find({ dailyRate: { $gt: 2400 } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
```

### 2. Vehicles with `dailyRate` greater than or equal to ₹2,800

**Query:**

```javascript
db.vehicles.find({ dailyRate: { $gte: 2800 } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q7. Find vehicles with fewer than three available units and at most one available unit.

### 1. Vehicles with fewer than 3 available units

**Query:**

```javascript
db.vehicles.find({ availableUnits: { $lt: 3 } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Vehicles with at most 1 available unit

**Query:**

```javascript
db.vehicles.find({ availableUnits: { $lte: 1 } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q8. Find vehicles whose daily rate is between ₹1,600 and ₹2,800, inclusive.

**Query:**

```javascript
db.vehicles.find({ dailyRate: { $gte: 1600, $lte: 2800 } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q9. Find vehicles in Hatchback or Sedan categories and vehicles outside both categories.

### 1. Vehicles in `Hatchback` or `Sedan` categories

**Query:**

```javascript
db.vehicles.find({ category: { $in: ["Hatchback", "Sedan"] } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Vehicles outside both categories

**Query:**

```javascript
db.vehicles.find({ category: { $nin: ["Hatchback", "Sedan"] } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q10. Find active vehicles with a daily rate at most ₹2,800 and at least two available units.

**Query:**

```javascript
db.vehicles.find({
  $and: [
    { active: true },
    { dailyRate: { $lte: 2800 } },
    { availableUnits: { $gte: 2 } }
  ]
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q11. Find vehicles that are inactive or have a daily rate below ₹1,500.

**Query:**

```javascript
db.vehicles.find({
  $or: [
    { active: false },
    { dailyRate: { $lt: 1500 } }
  ]
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q12. Find vehicle names starting with S and names ending with EV.

### 1. Vehicle names starting with `S`

**Query:**

```javascript
db.vehicles.find({ name: { $regex: "^s", $options: "i" } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Vehicle names ending with `EV`

**Query:**

```javascript
db.vehicles.find({ name: { $regex: "EV$", $options: "i" } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q13. Find records where insuranceIncluded exists, is absent, and is explicitly false.

### 1. Records where `insuranceIncluded` exists

**Query:**

```javascript
db.vehicles.find({ insuranceIncluded: { $exists: true } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Records where `insuranceIncluded` is absent

**Query:**

```javascript
db.vehicles.find({ insuranceIncluded: { $exists: false } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 3. Records where `insuranceIncluded` is explicitly `false`

**Query:**

```javascript
db.vehicles.find({ insuranceIncluded: false })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

---

# Section C – Embedded Documents and Arrays

## Q14. Find vehicles from the Coimbatore branch.

**Query:**

```javascript
db.vehicles.find({ "branch.city": "Coimbatore" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q15. Find vehicles with seven seats.

**Query:**

```javascript
db.vehicles.find({ "specifications.seats": 7 })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q16. Find vehicles with Diesel fuel and Automatic transmission.

**Query:**

```javascript
db.vehicles.find({
  "specifications.fuel": "Diesel",
  "specifications.transmission": "Automatic"
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q17. Find vehicles containing both family and premium tags.

**Query:**

```javascript
db.vehicles.find({ tags: { $all: ["family", "premium"] } })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q18. Find vehicles containing the eco tag.

**Query:**

```javascript
db.vehicles.find({ tags: "eco" })
```

**Output:**

```text
V109 – Nexon EV
V110 – Tiago EV
```

## Q19. Find vehicles with a Morning pickup slot having at least two units.

**Query:**

```javascript
db.vehicles.find({
  pickupSlots: {
    $elemMatch: {
      shift: "Morning",
      units: { $gte: 2 }
    }
  }
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q20. Find vehicles whose first pickup slot is Morning.

**Query:**

```javascript
db.vehicles.find({ "pickupSlots.0.shift": "Morning" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

---

# Section D – Projection, Sorting, Limit, and Skip

## Q21. Display `vehicleId`, `name`, and `dailyRate` for active vehicles, excluding `_id`.

**Query:**

```javascript
db.vehicles.find(
  { active: true },
  { _id: 0, vehicleId: 1, name: 1, dailyRate: 1 }
)
```

**Output:**

```javascript
[
  { vehicleId: 'V101', name: 'Swift', dailyRate: 1400 },
  { vehicleId: 'V103', name: 'City', dailyRate: 2350 },
  { vehicleId: 'V105', name: 'Creta', dailyRate: 2800 },
  { vehicleId: 'V107', name: 'Innova', dailyRate: 3800 },
  { vehicleId: 'V108', name: 'Ertiga', dailyRate: 2600 },
  { vehicleId: 'V109', name: 'Nexon EV', dailyRate: 3000 },
  { vehicleId: 'V110', name: 'Tiago EV Plus', dailyRate: 1950 },
  { vehicleId: 'V111', dailyRate: 2000, name: 'Aura' },
  { vehicleId: 'V101', name: 'Swift', dailyRate: 1400 },
  { vehicleId: 'V102', name: 'Baleno', dailyRate: 1600 },
  { vehicleId: 'V103', name: 'City', dailyRate: 2200 },
  { vehicleId: 'V105', name: 'Creta', dailyRate: 2800 },
  { vehicleId: 'V106', name: 'Seltos', dailyRate: 2800 },
  { vehicleId: 'V107', name: 'Innova', dailyRate: 3800 },
  { vehicleId: 'V108', name: 'Ertiga', dailyRate: 2600 },
  { vehicleId: 'V109', name: 'Nexon EV', dailyRate: 3000 }
]
```

## Q22. Display all fields except `tags` and `pickupSlots`, keeping `_id`.

**Query:**

```javascript
db.vehicles.find(
  {},
  { tags: 0, pickupSlots: 0 }
)
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' }
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    insuranceIncluded: false,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q23. Display `name`, `branch.city`, and `specifications.seats` for vehicles with at least three available units.

**Query:**

```javascript
db.vehicles.find(
  { availableUnits: { $gte: 3 } },
  {
    _id: 0,
    name: 1,
    "branch.city": 1,
    "specifications.seats": 1
  }
)
```

**Output:**

```javascript
[
  {
    name: 'Swift',
    branch: { city: 'Chennai' },
    specifications: { seats: 5 }
  },
  {
    name: 'City',
    branch: { city: 'Chennai' },
    specifications: { seats: 5 }
  },
  {
    name: 'Creta',
    branch: { city: 'Coimbatore' },
    specifications: { seats: 5 }
  },
  {
    name: 'Innova',
    branch: { city: 'Bengaluru' },
    specifications: { seats: 7 }
  },
  {
    name: 'Nexon EV',
    branch: { city: 'Bengaluru' },
    specifications: { seats: 5 }
  },
  {
    name: 'Swift',
    branch: { city: 'Chennai' },
    specifications: { seats: 5 }
  },
  {
    name: 'Baleno',
    branch: { city: 'Coimbatore' },
    specifications: { seats: 5 }
  },
  {
    name: 'City',
    branch: { city: 'Chennai' },
    specifications: { seats: 5 }
  },
  {
    name: 'Creta',
    branch: { city: 'Coimbatore' },
    specifications: { seats: 5 }
  },
  {
    name: 'Innova',
    branch: { city: 'Bengaluru' },
    specifications: { seats: 7 }
  },
  {
    name: 'Nexon EV',
    branch: { city: 'Bengaluru' },
    specifications: { seats: 5 }
  }
]
```

## Q24. Display active vehicles sorted by `dailyRate` descending and `vehicleId` ascending.

**Query:**

```javascript
db.vehicles.find({ active: true }).sort({
  dailyRate: -1,
  vehicleId: 1
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeac'),
    vehicleId: 'V109',
    name: 'Nexon EV',
    category: 'SUV',
    dailyRate: 3000,
    availableUnits: 3,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q25. Retrieve the three cheapest currently rentable models.

**Query:**

```javascript
db.vehicles.find(
  {
    active: true,
    availableUnits: { $gt: 0 }
  },
  {
    _id: 0,
    vehicleId: 1,
    name: 1,
    dailyRate: 1,
    availableUnits: 1
  }
)
  .sort({ dailyRate: 1, vehicleId: 1 })
  .limit(3)
```

**Output:**

```javascript
[
  {
    vehicleId: 'V101',
    name: 'Swift',
    dailyRate: 1400,
    availableUnits: 7
  },
  {
    vehicleId: 'V101',
    name: 'Swift',
    dailyRate: 1400,
    availableUnits: 6
  },
  {
    vehicleId: 'V102',
    name: 'Baleno',
    dailyRate: 1600,
    availableUnits: 4
  }
]
```

## Q26. Retrieve page 1 and page 2 with a page size of three.

### 1. Page 1 (skip 0, limit 3)

**Query:**

```javascript
// Page 1
db.vehicles.find({ active: true })
  .sort({ dailyRate: 1, vehicleId: 1 })
  .skip(0)
  .limit(3)
```

**Output:**

```javascript
  [
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
  ]
```

### 2. Page 2 (skip 3, limit 3)

**Query:**

```javascript
// Page 2
db.vehicles.find({ active: true })
  .sort({ dailyRate: 1, vehicleId: 1 })
  .skip(3)
  .limit(3)
```

**Output:**

```javascript
  [
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

---

# Section E – Update, Replacement, and Upsert (15 marks)

## Q27. Update V103's `dailyRate` and V105's nested `specifications.transmission` without replacing the documents.

### 1. Preview `V103`

**Query:**

```javascript
// Preview V103
db.vehicles.find({ vehicleId: "V103" })
```

**Output:**

```javascript
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Update `V103` `dailyRate`

**Query:**

```javascript
// Update V103
db.vehicles.updateOne(
  { vehicleId: "V103" },
  { $set: { dailyRate: 2350 } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 0,
  upsertedCount: 0
}
```

### 3. Verify `V103`

**Query:**

```javascript
// Verify V103
db.vehicles.find({ vehicleId: "V103" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 4. Preview `V105`

**Query:**

```javascript
// Preview V105
db.vehicles.find({ vehicleId: "V105" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 5. Update `V105` nested `specifications.transmission`

**Query:**

```javascript
// Update nested field
db.vehicles.updateOne(
  { vehicleId: "V105" },
  { $set: { "specifications.transmission": "Manual" } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 0,
  upsertedCount: 0
}
```

### 6. Verify `V105`

**Query:**

```javascript
// Verify V105
db.vehicles.find({ vehicleId: "V105" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q28. Deactivate all Coimbatore vehicles, verify the result, and reactivate the same records.

### 1. Preview Coimbatore vehicles

**Query:**

```javascript
// Preview
db.vehicles.find({ "branch.city": "Coimbatore" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Deactivate all Coimbatore vehicles

**Query:**

```javascript
// Deactivate
db.vehicles.updateMany(
  { "branch.city": "Coimbatore" },
  { $set: { active: false } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 6,
  modifiedCount: 6,
  upsertedCount: 0
}
```

### 3. Verify deactivation

**Query:**

```javascript
// Verify deactivation
db.vehicles.find({
  "branch.city": "Coimbatore",
  active: false
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: false,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: false,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: false,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: false,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: false,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: false,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 4. Reactivate all Coimbatore vehicles

**Query:**

```javascript
// Reactivate
db.vehicles.updateMany(
  { "branch.city": "Coimbatore" },
  { $set: { active: true } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 6,
  modifiedCount: 6,
  upsertedCount: 0
}
```

### 5. Verify reactivation

**Query:**

```javascript
// Verify reactivation
db.vehicles.find({
  "branch.city": "Coimbatore",
  active: true
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q29. Increment V101's `availableUnits` by two, then decrement it by one conditionally.

### 1. Preview `V101`

**Query:**

```javascript
// Preview
db.vehicles.find({ vehicleId: "V101" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 7,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Increment `V101` `availableUnits` by 2

**Query:**

```javascript
// Increment
db.vehicles.updateOne(
  { vehicleId: "V101" },
  { $inc: { availableUnits: 2 } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### 3. Verify after increment

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V101" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 9,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 4. Decrement `V101` `availableUnits` by 1 conditionally

**Query:**

```javascript
// Conditional decrement
db.vehicles.updateOne(
  {
    vehicleId: "V101",
    availableUnits: { $gte: 1 }
  },
  { $inc: { availableUnits: -1 } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### 5. Verify after decrement

**Query:**

```javascript
// Verify
db.vehicles.find({ vehicleId: "V101" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 8,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q30. Append a tag to V107, remove a tag from V108, and remove only `insuranceIncluded` from V104.

### 1. Append tag `"weekend"` to `V107`

**Query:**

```javascript
// Append to V107
db.vehicles.updateOne(
  { vehicleId: "V107" },
  { $push: { tags: "weekend" } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### 2. Verify `V107`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V107" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 3. Remove tag `"budget"` from `V108`

**Query:**

```javascript
// Remove from V108
db.vehicles.updateOne(
  { vehicleId: "V108" },
  { $pull: { tags: "budget" } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 0,
  upsertedCount: 0
}
```

### 4. Verify `V108`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V108" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 5. Remove only `insuranceIncluded` from `V104`

**Query:**

```javascript
// Remove only insuranceIncluded from V104
db.vehicles.updateOne(
  { vehicleId: "V104" },
  { $unset: { insuranceIncluded: "" } }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### 6. Verify `V104`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V104" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q31. Replace the entire V110 record while preserving its `_id`.

### 1. Preview `V110`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V110" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Replace `V110` document

**Query:**

```javascript
db.vehicles.replaceOne(
  { vehicleId: "V110" },
  {
    vehicleId: "V110",
    name: "Tiago EV Plus",
    category: "Hatchback",
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: "CHN-01", city: "Chennai" },
    specifications: {
      seats: 5,
      fuel: "Electric",
      transmission: "Automatic"
    },
    tags: ["eco", "city"],
    pickupSlots: [
      { shift: "Morning", units: 1 },
      { shift: "Evening", units: 1 }
    ],
    createdAt: ISODate("2026-12-01T00:00:00Z")
  }
)

```

**Output:**

```javascript
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### 3. Verify `V110`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V110" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

## Q32. Upsert V111 twice, then verify one record and an unchanged original `createdAt`.

### 1. First upsert for `V111` (`dailyRate: 1900`)

**Query:**

```javascript
db.vehicles.updateOne(
  { vehicleId: "V111" },
  {
    $set: {
      name: "Aura",
      category: "Sedan",
      dailyRate: 1900,
      availableUnits: 2,
      active: true,
      branch: { branchId: "CBE-01", city: "Coimbatore" },
      specifications: { seats: 5, fuel: "Petrol", transmission: "Manual" },
      tags: ["budget", "city"],
      pickupSlots: [
        { shift: "Morning", units: 1 },
        { shift: "Evening", units: 1 }
      ],
      insuranceIncluded: true
    },
    $setOnInsert: { createdAt: new Date() }
  },
  { upsert: true }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### 2. Second upsert for `V111` (`dailyRate: 2000`)

**Query:**

```javascript
// Repeat using the same filter and set dailyRate to 2000
db.vehicles.updateOne(
  { vehicleId: "V111" },
  {
    $set: {
      name: "Aura",
      category: "Sedan",
      dailyRate: 2000,
      availableUnits: 2,
      active: true,
      branch: { branchId: "CBE-01", city: "Coimbatore" },
      specifications: { seats: 5, fuel: "Petrol", transmission: "Manual" },
      tags: ["budget", "city"],
      pickupSlots: [
        { shift: "Morning", units: 1 },
        { shift: "Evening", units: 1 }
      ],
      insuranceIncluded: true
    },
    $setOnInsert: { createdAt: new Date() }
  },
  { upsert: true }
)
```

**Output:**

```javascript
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### 3. Count `V111` documents

**Query:**

```javascript
db.vehicles.countDocuments({ vehicleId: "V111" })
```

**Output:**

```text
output : 1
```

### 4. Verify `V111`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V111" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  }
]
```

---

# Section F – Deletion and Evidence (10 marks)

## Q33. Remove the discontinued V104 record using a single-document deletion after previewing the matching document.

### 1. Preview `V104`

**Query:**

```javascript
// Preview
db.vehicles.find({ vehicleId: "V104" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea7'),
    vehicleId: 'V104',
    name: 'Verna',
    category: 'Sedan',
    dailyRate: 2400,
    availableUnits: 0,
    active: false,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'business', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Delete `V104`

**Query:**

```javascript
// Delete
db.vehicles.deleteOne({ vehicleId: "V104" })
```

**Output:**

```javascript
{ acknowledged: true, deletedCount: 1 }
```

### 3. Verify deletion of `V104`

**Query:**

```javascript
// Verify
db.vehicles.find({ vehicleId: "V104" })
```

**Output:**

```text
ouput - nill
```

### 4. Count `V104` documents

**Query:**

```javascript
db.vehicles.countDocuments({ vehicleId: "V104" })
```

**Output:**

```text
output - 0
```

## Q34. Preview V102 and V106 using a list-membership filter, then delete both in one multi-document operation.

### 1. Preview `V102` and `V106`

**Query:**

```javascript
// Preview
db.vehicles.find({
  vehicleId: { $in: ["V102", "V106"] }
})
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea5'),
    vehicleId: 'V102',
    name: 'Baleno',
    category: 'Hatchback',
    dailyRate: 1600,
    availableUnits: 4,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Automatic' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 4 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea9'),
    vehicleId: 'V106',
    name: 'Seltos',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 2,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'business' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 2. Delete `V102` and `V106`

**Query:**

```javascript
// Delete
db.vehicles.deleteMany({
  vehicleId: { $in: ["V102", "V106"] }
})
```

**Output:**

```javascript
{ acknowledged: true, deletedCount: 2 }
```

### 3. Verify deletion of `V102` and `V106`

**Query:**

```javascript
// Verify
db.vehicles.find({
  vehicleId: { $in: ["V102", "V106"] }
})
```

**Output:**

```text
output - nill
```

### 4. Count `V102` and `V106` documents

**Query:**

```javascript
db.vehicles.countDocuments({
  vehicleId: { $in: ["V102", "V106"] }
})
```

**Output:**

```text
output - 0
```

## Q35. Report the final document count and verify the updated records.

### 1. Final document count

**Query:**

```javascript
// Final document count
db.vehicles.countDocuments()
```

**Output:**

```text
output - 15
```

### 2. Verify `V101`

**Query:**

```javascript
// Verify updated records
db.vehicles.find({ vehicleId: "V101" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1292d6202874edcebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 8,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39b8a6c89a5668cebea4'),
    vehicleId: 'V101',
    name: 'Swift',
    category: 'Hatchback',
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 4 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 3. Verify `V103`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V103" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2350,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea6'),
    vehicleId: 'V103',
    name: 'City',
    category: 'Sedan',
    dailyRate: 2200,
    availableUnits: 3,
    active: true,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'business', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 4. Verify `V105`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V105" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Manual' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebea8'),
    vehicleId: 'V105',
    name: 'Creta',
    category: 'SUV',
    dailyRate: 2800,
    availableUnits: 5,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 5, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'premium' ],
    pickupSlots: [ { shift: 'Morning', units: 3 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 5. Verify `V107`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V107" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport', 'weekend', 'weekend' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeaa'),
    vehicleId: 'V107',
    name: 'Innova',
    category: 'Van',
    dailyRate: 3800,
    availableUnits: 4,
    active: true,
    branch: { code: 'BLR-01', city: 'Bengaluru' },
    specifications: { seats: 7, fuel: 'Diesel', transmission: 'Automatic' },
    tags: [ 'family', 'airport' ],
    pickupSlots: [ { shift: 'Morning', units: 2 }, { shift: 'Evening', units: 2 } ],
    insuranceIncluded: true,
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 6. Verify `V108`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V108" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebeab'),
    vehicleId: 'V108',
    name: 'Ertiga',
    category: 'Van',
    dailyRate: 2600,
    availableUnits: 1,
    active: true,
    branch: { code: 'CBE-01', city: 'Coimbatore' },
    specifications: { seats: 7, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'family', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 7. Verify `V110`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V110" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d12a3d6202874edcebead'),
    vehicleId: 'V110',
    name: 'Tiago EV Plus',
    category: 'Hatchback',
    dailyRate: 1950,
    availableUnits: 2,
    active: true,
    branch: { branchId: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'city' ],
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  },
  {
    _id: ObjectId('6b2f39cda6c89a5668cebead'),
    vehicleId: 'V110',
    name: 'Tiago EV',
    category: 'Hatchback',
    dailyRate: 1800,
    availableUnits: 0,
    active: false,
    branch: { code: 'CHN-01', city: 'Chennai' },
    specifications: { seats: 5, fuel: 'Electric', transmission: 'Automatic' },
    tags: [ 'eco', 'budget' ],
    pickupSlots: [ { shift: 'Morning', units: 0 }, { shift: 'Evening', units: 0 } ],
    createdAt: ISODate('2026-12-01T00:00:00.000Z')
  }
]
```

### 8. Verify `V111`

**Query:**

```javascript
db.vehicles.find({ vehicleId: "V111" })
```

**Output:**

```javascript
[
  {
    _id: ObjectId('6b2d1f1a5c159a8f3379574f'),
    vehicleId: 'V111',
    active: true,
    availableUnits: 2,
    branch: { branchId: 'CBE-01', city: 'Coimbatore' },
    category: 'Sedan',
    createdAt: ISODate('2026-12-24T13:33:14.737Z'),
    dailyRate: 2000,
    insuranceIncluded: true,
    name: 'Aura',
    pickupSlots: [ { shift: 'Morning', units: 1 }, { shift: 'Evening', units: 1 } ],
    specifications: { seats: 5, fuel: 'Petrol', transmission: 'Manual' },
    tags: [ 'budget', 'city' ]
  }
]
```

### 9. Confirm deleted records (`V102`, `V104`, `V106`) are absent

**Query:**

```javascript
// Confirm deleted records are absent
db.vehicles.find({
  vehicleId: { $in: ["V102", "V104", "V106"] }
})
```

**Output:**

```text
output - nill
```
