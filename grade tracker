import json
import os

FILE = "students.json"

def load_data():
    if os.path.exists(FILE):
        with open(FILE, "r") as f:
            return json.load(f)
    return {}

def save_data(data):
    with open(FILE, "w") as f:
        json.dump(data, f, indent=4)

def get_grade(avg):
    if avg >= 90: return "A+"
    elif avg >= 80: return "A"
    elif avg >= 70: return "B"
    elif avg >= 60: return "C"
    elif avg >= 50: return "D"
    else: return "F"

def add_student(data):
    name = input("Enter student name: ").strip()
    if name in data:
        print(f"Student '{name}' already exists.")
        return
    subjects = {}
    n = int(input("How many subjects? "))
    for i in range(n):
        sub = input(f"  Subject {i+1} name: ").strip()
        while True:
            try:
                mark = float(input(f"  Marks for {sub} (0-100): "))
                if 0 <= mark <= 100:
                    break
                print("  Marks must be between 0 and 100.")
            except ValueError:
                print("  Invalid input. Enter a number.")
        subjects[sub] = mark
    data[name] = subjects
    save_data(data)
    print(f"\n✓ Student '{name}' added successfully!")

def view_student(data):
    name = input("Enter student name: ").strip()
    if name not in data:
        print(f"Student '{name}' not found.")
        return
    subjects = data[name]
    avg = sum(subjects.values()) / len(subjects)
    grade = get_grade(avg)
    print(f"\n{'='*35}")
    print(f"  Report Card — {name}")
    print(f"{'='*35}")
    for sub, mark in subjects.items():
        print(f"  {sub:<20} : {mark:.1f}")
    print(f"{'─'*35}")
    print(f"  {'Average':<20} : {avg:.2f}")
    print(f"  {'Grade':<20} : {grade}")
    print(f"{'='*35}")

def view_all(data):
    if not data:
        print("No students found.")
        return
    print(f"\n{'='*50}")
    print(f"  {'Name':<20} {'Average':>10} {'Grade':>8}")
    print(f"{'─'*50}")
    for name, subjects in data.items():
        avg = sum(subjects.values()) / len(subjects)
        grade = get_grade(avg)
        print(f"  {name:<20} {avg:>10.2f} {grade:>8}")
    print(f"{'='*50}")

def delete_student(data):
    name = input("Enter student name to delete: ").strip()
    if name not in data:
        print(f"Student '{name}' not found.")
        return
    confirm = input(f"Are you sure you want to delete '{name}'? (yes/no): ")
    if confirm.lower() == "yes":
        del data[name]
        save_data(data)
        print(f"✓ Student '{name}' deleted.")
    else:
        print("Deletion cancelled.")

def main():
    print("=" * 40)
    print("     STUDENT GRADE TRACKER")
    print("=" * 40)
    data = load_data()

    while True:
        print("\nMenu:")
        print("  1. Add Student")
        print("  2. View Student Report")
        print("  3. View All Students")
        print("  4. Delete Student")
        print("  5. Exit")
        print("-" * 40)
        choice = input("Enter choice (1-5): ").strip()

        if choice == '1':
            add_student(data)
        elif choice == '2':
            view_student(data)
        elif choice == '3':
            view_all(data)
        elif choice == '4':
            delete_student(data)
        elif choice == '5':
            print("\nGoodbye!")
            break
        else:
            print("Invalid choice. Please enter 1-5.")

if __name__ == "__main__":
    main()
