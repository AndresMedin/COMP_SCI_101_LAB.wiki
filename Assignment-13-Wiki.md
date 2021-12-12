This is the wiki for assignment 13

* This assignment has two files that are included *
> Assignment_Grade_Test.py

*** This part of the code has a 3 functions that allow the code to work properly. They are the median, average, and the total of the entire outcome. Putting these three funcitons together in a class allows them to run.

* Functions for median

def test_median_one(self):
    result = Grades.median([2, 5, 1])
    self.assertEqual(result, 2, 'The median function should return 2')
        
def test_median_two(self):
    result = Grades.median([5, 2, 1, 3])
    self.assertEqual(result, 2.5, 'The median function should return 2.5')

def test_median_three(self):
    with self.assertRaises(ValueError):
        result = Grades.median([])

* Functions for average

def test_average_returns_nan(self):
    result = Grades.average([])
    self.assertIs(math.nan, result, 'The average function should return nan') 
    
def test_average_one(self):
    result = Grades.average([2, 5, 9])
    self.assertAlmostEqual(result, 5.3333, 4, 'The average function should return 5.3333') 

def test_average_two(self):
    result = Grades.average([2, 15, 22, 9])
    self.assertAlmostEqual(result, 12, 4, 'The average function should return 12')

* Functions for totals

def test_total_returns_0(self):      
    result = Grades.total([])
    self.assertEqual(result, 0, 'The total function should return 0')

def test_total_returns_of_list(self):
    result = Grades.total([1, 10,22])
    self.assertEqual(result, 33, 'The total function should return 33')


>Grades.py

* Format of median

def median(values:list):
    length = len(values)
    values = sorted(values)
       
    if values == []:
        raise ValueError
    elif length % 2 == 0:
        med1 = int((length/2) - 1)
        med2 = int(length/2)
        median = float(values[med1] + values[med2])/2
        return median
    else:
        median = values[int((length-1)/2)]
        return median

* Format of average 

def average(values:list):
    if values == []:
        return math.nan
    else:
        sum_values = sum(values)
        avg = sum_values/len(values)
        return float(avg)       

*Format of total

def total(values:list):
    return sum(values)


