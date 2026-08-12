class profile:
    
    name = "Patrick."
    age = 19           
    height = 5.7
    color = "Red"
    
    print(f"Name: {name}")
    print(f"Age: {age}")
    print(f"height: {height}")
    print(f"fav color: {color}")

print("-" * 1)

class Profile:
    def introduce(self):
        
        name = ('Patrick.')
        age = ('19')      
        height = ('5.7')
        favcolor = ('Red')
        print('My name is ' + name + '. I am ' + age + '. My height is ' + height + 'cm, and My favorite color is ' + favcolor + '.')
        
p = Profile()
p.introduce()
