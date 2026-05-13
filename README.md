fruits = {
    "Apple": "Red",
    "Orange" : "Orange",
    "Grapes" : "Green"
}
print(fruits)
new_fruit = {"Banana": "Yellow"}   #this add the new element(Banana)
fruits.update(new_fruit)
print(fruits)

#to find key and value
print(fruits.keys())
print(fruits.values())

#To update
fruits["Apple"] = "Green"
print(fruits)

#anothe way of update
appclr = {"Apple" : "Green"}
fruits.update(appclr)
print(fruits)

#only the keys
print(fruits.keys())

#only the values
print(fruits.values())

#to check the element exist or not
print(fruits.get("Orange","Not Found"))

#to get the value of element safely using .get() method.
print(fruits.get("Mango","Not Found"))

fruit1 = {
    "Apple": "Red",
    "Orange" : "Orange",
    "Grapes" : "Green"
}

fruit2 = {
    "Strawbeey": "Pink",
    "Cocoa" : "Black",
    "Blonde" : "Orange"
}

fruit = fruit1 | fruit2
print("combination of both is", fruit)
