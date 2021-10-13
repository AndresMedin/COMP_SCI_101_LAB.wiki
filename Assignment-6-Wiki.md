Assignment 6 wiki

* In this section of the code, I made 3 functions that allowed me to be able to decrypt a text and encrypt the code based on the users input, in both of them i used a loop that took the length of the input to get an outout based on how much wanted to be encrypted or decrypted. Lastly the last function is to print out the outcome of ehatever was picked.

def encrypt(text,s): 
    result = "" 
    for i in range(len(text)): 
        char = text[i] 
  
        if (char.isupper()): 
            result += chr((ord(char) + s-65) % 26 + 65) 
  
        elif(char.islower()): 
            result += chr((ord(char) + s - 97) % 26 + 97) 
        else:
            result+= char
  
    return result 
    
def decrypt(text,s): 
    result = "" 
 
    for i in range(len(text)): 
        char = text[i] 
        if (char.isupper()): 
            result += chr((ord(char) - s-65) % 26 + 65) 
  
        elif(char.islower()): 
            result += chr((ord(char) - s - 97) % 26 + 97) 
        
        else:
            result+= char
            
    return result 
    
def printMenu():
    print("\nMain Menu")
    print("1) Encode a String")
    print("2) Decode a String")
    print("Q) Quit")
    print("Enter your selection ==>",end='')

* For the choice section I made a while loop that allowed each function to work with the need input to display it to make the functions work.

choice = 1

while(choice !=3):
    printMenu()
    choice = input()
    if choice =='1':
        print("\nEnter (brief) text to encrypt : ",end='')
        text = input()
        print("\nEnter the number to shift letters by: ",end='')
        shift = int(input())
        ans = encrypt(text,shift)
        print("\nEncrypted : ",ans)
    elif choice == '2':
        print("\nEnter (brief) text to decrypt : ",end='')
        text = input()
        print("\nEnter the number to shift letters by: ",end='')
        shift = int(input())
        ans = decrypt(text,shift)
        print("\nDecrypted : ",ans)
    elif choice == 'Q':
        break
    else:
        print("\nWrong Input")