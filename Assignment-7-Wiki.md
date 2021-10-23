This is the wiki for assignment 7

* This function asks for the user to input the mpg and if the input is wrong it ask to fix it within the certain value.

def get_minimum_mpg():
    while True:
        try:
            min_mpg=float(input("Enter the minimum mpg ==> "))
            if min_mpg<0:
                print('Fuel economy given must be greater than 0')
            elif min_mpg>100:
                print('Fuel economy must be less than 100')
            else:
                return min_mpg
        except:
            print('You must enter a number for the fuel economy')

* Within this function it asks the user for the input of what they are looking for, once that is input it the function scans the file and looks for this value.

def get_input_file():
    while True:
        file_name=input('Enter the name of the input vehicle file ==> ')
        try:
            with open(file_name,'r') as read_file:
                return [[data.strip() for data in line.strip().split('\t')] for line in read_file.readlines()]

        except:
            print('Could not open file',file_name)

* This other file does the same thing but goes through the other file looking for the file output needed.

def write_to_file(min_mileage,file_data):
    while True:
        try:
            file_name = input('Enter the name of the file to output to ==> ')
            with open(file_name,'w') as write_file:
                for data in file_data:
                    try:
                        if min_mileage>=float(data[7]):
                            write_file.write('{0:<5}{1:<40}{2:<40}{3:>10}\n'.format(data[0],\
                            data[1],data[2],data[7]))
                    except:
                        print('Could not convert value invalid for vehicle',data[0],data[1],data[2])
        except:
            print('There is an IO Error',file_name)


def main():
    min_mileage=get_minimum_mpg()
    file_data=get_input_file()[1:]
    write_to_file(min_mileage,file_data)

main()
