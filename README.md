# ROSANTO_CYRUZ_BSIT2A_REF08-04-26class profile:
    
    name = "Cyruz R."
    age = 19           
    height = 5.9
    color = "Green"
    
    print(f"Name: {name}")
    print(f"Age: {age}")
    print(f"height: {height}")
    print(f"fav color: {color}")

print("-" * 1)

class Profile:
    def introduce(self):
        
        name = ('Cyruz R.')
        age = ('19')      
        height = ('5.9')
        favcolor = ('Green')
        print('My name is ' + name + '. I am ' + age + '. My height is ' + height + 'cm, and My favorite color is ' + favcolor + '.')
p = Profile()
p.introduce()

class Profile:
    def introduce(self):
        
        name = input('Cyruz R.')
        age = input('19')      
        height = input('5.9')
        favcolor = input('Green')
        print('My name is ' + name + '. I am ' + age + '. My height is ' + height + 'cm, and My favorite color is ' + favcolor + '.')
p = Profile()
p.introduce(
