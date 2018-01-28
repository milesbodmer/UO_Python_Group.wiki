We discussed how sometimes if you copy over a variable and makes changes it will effect the original variable.  I found the code that lets you see this problem.  It has to do with how lists work in this example.

# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Create areas_copy
areas_copy = areas

# Change areas_copy
areas_copy[0] = 5.0

# Print areas
print(areas)