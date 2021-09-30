Welcome to the COMP_SCI_101_LAB Assignment 3 wiki!
This is my process of how I put together my coding for assignment 3

* This allowed me to ask the user to input a the remainder of the number they were thinking.
   while(True):
       print("What is the remainder when your number is divide by ",i," ?",end="")
       r=int(input())

* Once the user input the number, and the value is less than 0 it will prompt out to input a valid input.
   if(r<0):
      print("The value entered must be 0 or greater")
      continue

* This part of the loop makes the user input the value within the 'i' (input)
  elif(r>=int(i)):
      print("The value entered must be less than ",i)
      continue

* This part allows the code to keep going once the 'i' falls under all the right if and elif statements
  else:
      if(i!='7'):
      print()
      res.append(r)
      break
* Having this allows us to find the value based on the information that was given and guess the number 
  for val in range(1,101):
       if(val%3 == res[0] and val%5 == res[1] and val%7 == res[2]):
           print("Your number was ",str(val))
           print("How amazing is that?\n")
           break
* Once the game is over, we give the player to see if they would like to play again
  choice=''
  while(True):
      print("Do you want to play the game again?Y to continue,N to quit ==> ",end="")
      choice=input()
      if(choice=='n' or choice=='N' or choice=='y' or choice=='y'):
          break
      else:
          continue       
  if(choice=='n' or choice=='N'):
      break
  elif(choice=='y' or choice=='Y'):
      print()
      continue
