# Python code
import json
from datetime import date

# list to save my transactions
transactions = []

def Collectamounts():
    '''
    collect the amount and validate it
    parameter=>null
    return=>int
    '''
    while True:
        read = input('Enter the amount : ')
        try:
            amount = int(read)
            if amount >= 0:  # amount should not be negative.
                break
            else:
                print('Invalid amount. Try again.\n')
        except ValueError:
            print('Invalid amount. Try again.\n')
    return amount

def collectInfo():
    '''
    collect the reason from the user and return it
    parameter=>null
    return=>string
    '''
    return input('Enter the Reason : ')

def collectType():
    '''
    collect the type from user and validate it and return it
    parameter=>null
    return=>string
    '''
    while True:
        read = input('Enter the type of the transaction (Income/Expense) : ')
        if read.lower() in ["expense", "income"]:
            return read.lower()
        else:
            print('Invalid type. Try again.\n')

def collectDate():
    '''
    return today date
    parameter=>null
    return=>string(YYYY-MM-dd)
    '''
    return str(date.today())

def LookupByDate():
    '''
    lookup in the transactions by user input date
    parametr=>null
    return=>List
    '''
    while True:
        num = input("Enter the date in the format (YYYY-MM) : ")
        try:
            year, month = map(int, num.split('-'))
            if 2024 <= year and 1 <= month <= 12:
                records = [(index, obj) for index, obj in enumerate(transactions) if obj[3].startswith(num)]
                return records
            else:
                print('Invalid values. Try again.\n')
        except ValueError:
            print('Invalid pattern. Try again.\n')

def lookupByType():
    '''
    lookup in the transactions by user input type(Income/Expense)
    parameter=>null
    return=>List(tuple)
    '''
    x = collectType()
    return [(index, obj) for index, obj in enumerate(transactions) if obj[2] == x]

def lookupByDateAndType():
    '''
    lookup in the transactions by user input type and Date
    parameter=>null
    return=>List(tuple)
    '''
    day = LookupByDate()
    types = lookupByType()
    return list(set(day) & set(types))

def getMenuInputs(end, start=1):
    '''
    Get integer input and validate and return
    parameter=>(end,start=1)
    return=>int
    '''
    while True:
        try:
            num = int(input("Select your record\n"))
            if start <= num <= end:
                return num
            else:
                print('Invalid choice. Try again.\n')
        except ValueError:
            print('Invalid choice. Try again.\n')

def updateTransactionMenu():
    '''
    show menu and get integer input and validate it
    parameter=>null
    return=>int
    '''
    while True:
        try:
            num = int(input("Select your filter\n\t1.Change amount\n\t2.Change Info\n\t3.Change Type\n\t4.Back\n"))
            if num in [1, 2, 3, 4]:
                return num
            else:
                print('Invalid filter. Try again.\n')
        except ValueError:
            print('Invalid filter. Try again.\n')

def updateRecord(record, index, value, index_in_transactions):
    '''
    update transactions list
    parameters=>record, index, value, index_in_transactions
    return=>list
    '''
    record[index] = value
    transactions[index_in_transactions] = record
    save_transactions()
    print("-" * 30 + "\nUpdated !\n" + "-" * 30 + "\n")

def printRecords(records, with_numbers=True):
    '''
    print the data
    parameters=>records, with_numbers=True
    return=>list
    '''
    i = 1
    for index, record in records:
        if with_numbers:
            print(f"{i}.\tAmount: {record[0]}, Info: {record[1]}, Type: {record[2]}, Date: {record[3]}")
        else:
            item = str(record[0]).ljust(20, " ") + record[1].ljust(20, " ") + record[2].ljust(20, " ") + record[
                3].ljust(20, " ")
            print(item)
        i += 1
    if with_numbers:
        print(f"{i}.\tBack")

def selectSummaryMenu():
    '''
    Show menu, get int input, validate and return
    parameters=>null
    return=>int(input)
    '''
    while True:
        try:
            num = int(input("Select your filter\n\t1.By date (YYYY-MM)\n\t2.By type\n\t3.By date and type\n\t4.Back\n"))
            if num in [1, 2, 3, 4]:
                return num
            else:
                print('Invalid filter. Try again.\n')
        except ValueError:
            print('Invalid filter. Try again.\n')

# File handling functions
def load_transactions():
    '''
    data load from json file
    parameters=>null
    return=>null
    '''
    try:
        with open("SampleJSONFile.json", "r") as file:
            transactions.extend(json.load(file))
    except FileNotFoundError:
        pass

def save_transactions():
    '''
    save data to the json file
    parameters=>null
    return=>null
    '''
    with open("SampleJSONFile.json", 'w') as file:
        json.dump(transactions, file, indent=4)

# Feature implementations
def add_transaction():    #read and write
    '''
    add new data to the json file
    parameters=>null
    return=>null
    '''
    amount = Collectamounts()
    info = collectInfo()
    types = collectType()
    today = collectDate()

    transactions.append([amount, info, types, today])
    save_transactions()
    print("-" * 30 + "\nAdded !\n" + "-" * 30 + "\n")
    
    

def view_transactions():
    '''
    show data in a format
    parameters=>null
    return=>null
    '''
    print("Transactions:\n")
    printRecords(enumerate(transactions, start=1))

def update_transaction():
    '''
    updating the data use the date
    parameters=>null
    return=>null
    '''
    records = LookupByDate()

    print("Existing transactions:\n")
    printRecords(records)

    record_index = getMenuInputs(len(records))

    if record_index == len(records) + 1:  # Go back
        return

    while True:
        menu = updateTransactionMenu()
        if menu == 1:
            amount = Collectamounts()
            updateRecord(records[record_index - 1][1], 0, amount, records[record_index - 1][0])
        elif menu == 2:
            info = collectInfo()
            updateRecord(records[record_index - 1][1], 1, info, records[record_index - 1][0])
        elif menu == 3:
            types = collectType()
            updateRecord(records[record_index - 1][1], 2, types, records[record_index - 1][0])
        else:
            break

def delete_transaction():
    '''
    delete data by date
    parameters=>null
    return=null
    '''
    records = LookupByDate()

    print("Existing transactions:\n")
    printRecords(records)

    record_index = getMenuInputs(len(records))

    if record_index == len(records) + 1:  # Go back
        return

    transactions.pop(records[record_index - 1][0])
    save_transactions()
    print("-" * 30 + "\nDeleted !\n" + "-" * 30 + "\n")

def display_summary():
    '''
    Show data with respect to the date or the type or both date and type
    parameter=>null
    return=>null
    '''
    while True:
        menu = selectSummaryMenu()
        if menu == 1:
            records = LookupByDate()
        elif menu == 2:
            records = lookupByType()
        elif menu == 3:
            records = lookupByDateAndType()
        else:  # Go back
            return

        print("Summary:\n")
        printRecords(records, with_numbers=False)

        total_income = sum(record[0] for _, record in records if record[2] == "income")
        total_expense = sum(record[0] for _, record in records if record[2] == "expense")

        print("-" * 50)
        if menu == 1:
            print(f"Total income in the month  : Rs. {total_income}")
            print(f"Total expense in the month : Rs. {total_expense}")
            print(f"Balance in the month       : Rs. {total_income - total_expense}")
        elif menu == 2:
            print(f"Total income   : Rs. {total_income}")
            print(f"Total expense  : Rs. {total_expense}")
        else:
            print(f"Total income in the month   : Rs. {total_income}")
            print(f"Total expense in the month  : Rs. {total_expense}")
        print("-" * 50 + "\n")

def main_menu():
    load_transactions()
    while True:
        print("\nPersonal Finance Tracker")
        print("1. Add Transaction")
        print("2. View Transactions")
        print("3. Update Transaction")
        print("4. Delete Transaction")
        print("5. Display Summary")
        print("6. Exit")
        choice = input("Enter your choice: ")

        if choice == '1':
            add_transaction()
        elif choice == '2':
            view_transactions()
        elif choice == '3':
            update_transaction()
        elif choice == '4':
            delete_transaction()
        elif choice == '5':
            display_summary()
        elif choice == '6':
            print("Exiting program.")
            break
        else:
            print("Invalid choice. Please try again.")

if __name__ == "__main__":
    main_menu()


