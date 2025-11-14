# -------------------------------------------
# Interactive Data Redundancy Removal System
# -------------------------------------------

database = []   # Start with an empty database

def is_redundant(item):
    return item.lower() in database

def validate_and_insert(item):
    if is_redundant(item):
        print(f"[❌] '{item}' is redundant. Not added.")
    else:
        database.append(item.lower())
        print(f"[✅] '{item}' added successfully.")

print("=== DATA REDUNDANCY REMOVAL SYSTEM ===")

# Enter initial database items
print("\nEnter initial database items (type 'done' to finish):")
while True:
    item = input("Add item: ")
    if item.lower() == "done":
        break
    database.append(item.lower())

print("\nInitial Database:", database)

# Classify test items
print("\nEnter data to test redundancy (type 'done' to stop):")
while True:
    test_item = input("Test item: ")
    if test_item.lower() == "done":
        break
    
    if is_redundant(test_item):
        print(f"'{test_item}' → Redundant")
    else:
        print(f"'{test_item}' → Not redundant")

# Insert new data into database
print("\nEnter data to insert (type 'done' to stop):")
while True:
    new_item = input("Insert item: ")
    if new_item.lower() == "done":
        break
    validate_and_insert(new_item)

print("\nFinal Database:", database)
