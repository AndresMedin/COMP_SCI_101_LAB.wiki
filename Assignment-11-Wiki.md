Wiki for Assignment 11

Inside the class Clock statament we start off with this function that accepts these arguments.

* def __init__(self, hour, minute, second, clock_type = 0):
    self.hour = hour
    self.minute = minute
    self.second = second
    self.clock_type = clock_type

This function implements to print prefered outputs.

* def __str__(self):
    if(self.clock_type == 0):     
      return "{:02d}:{:02d}:{:02d}".format(self.hour, self.minute, self.second)
    else:
      return "{:02d}:{:02d}:{:02d}".format(self.hour, self.minute, self.second, 'pm' if self.hour < 11 else 'am')

The last function is a tick funciton, this allows us to increment, in case the code reaches 60 then it resets.

* def tick(self):
    self.second += 1
    if(self.second == 60):
      self.second = 0
      self.minute += 1
    else:
      return
    if(self.minute == 60):
      self.minute = 0
      self.hour += 1
    else:
      return
    if(self.hour == 24):
      self.hour = 0

we attach the clock_type  argument that was given to us to let the code repeat.

* clock = Clock(h, m, s, 1)
while True:
  print(clock)
  clock.tick()
  time.sleep(1)

These are just values we created to let the code and user input information that is needed.

* h = int(input('What is the current hour ==> '))
m = int(input('What is the current minute ==> '))
s = int(input('What is the current second ==> '))