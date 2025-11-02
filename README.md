# Name: KUBER SHARMA
# Date: November 02, 2025
# Project Title: Daily Calorie Tracker

print("Welcome to the Daily Calorie Tracker!")
print("This tool helps you log your meals and monitor your daily calorie intake.\n")

# Task 2: Input & Data Collection
num_meals = int(input("How many meals would you like to log today? "))
meal_names = []
calorie_amounts = []

for i in range(num_meals):
    meal = input(f"Enter name for meal {i + 1}: ")
    calories = float(input(f"Enter calories for '{meal}': "))
    meal_names.append(meal)
    calorie_amounts.append(calories)

# Task 3: Calorie Calculations
total_calories = sum(calorie_amounts)
average_calories = total_calories / num_meals if num_meals > 0 else 0
daily_limit = float(input("\nEnter your daily calorie limit: "))

# Task 4: Exceed Limit Warning System
if total_calories > daily_limit:
    status_message = "⚠️ Warning: You have exceeded your daily calorie limit!"
else:
    status_message = "✅ Great job! You are within your daily calorie limit."

# Task 5: Neatly Formatted Output
print("\n" + "="*40)
print("        DAILY CALORIE SUMMARY")
print("="*40)
print(f"{'Meal Name':<15} {'Calories':>10}")
print("-" * 30)

for meal, cal in zip(meal_names, calorie_amounts):
    print(f"{meal:<15} {cal:>10.2f}")

print("-" * 30)
print(f"{'Total:':<15} {total_calories:>10.2f}")
print(f"{'Average:':<15} {average_calories:>10.2f}")
print("\n" + status_message)
print("="*40)

# Task 6 (Bonus): Save Session Log to File
save_choice = input("\nWould you like to save this report to a file? (yes/no): ").strip().lower()

if save_choice == "yes":
    from datetime import datetime
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    filename = f"calorie_log_{datetime.now().strftime('%Y%m%d_%H%M%S')}.txt"
    
    with open(filename, "w") as file:
        file.write(f"Daily Calorie Tracker Report\n")
        file.write(f"Generated on: {timestamp}\n")
        file.write("="*40 + "\n")
        file.write(f"{'Meal Name':<15} {'Calories':>10}\n")
        file.write("-"*30 + "\n")
        for meal, cal in zip(meal_names, calorie_amounts):
            file.write(f"{meal:<15} {cal:>10.2f}\n")
        file.write("-"*30 + "\n")
        file.write(f"{'Total:':<15} {total_calories:>10.2f}\n")
        file.write(f"{'Average:':<15} {average_calories:>10.2f}\n")
        file.write(f"\nDaily Limit: {daily_limit:.2f}\n")
        file.write(status_message + "\n")
    
    print(f"\n✅ Report saved successfully as '{filename}'!")
else:
    print("\nReport not saved.")

print("\nThank you for using the Daily Calorie Tracker!")
