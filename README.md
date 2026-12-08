# number
my_list = [1, 2, 2, 3, 1, "ali", "reza", "ali"]

frequency = {}

for x in my_list:
    if x in frequency:
        frequency[x] += 1
    else:
        frequency[x] = 1

print(frequency)
