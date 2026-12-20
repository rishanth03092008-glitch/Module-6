# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
# Program to demonstrate Encapsulation using private member variables

class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth
        self.display()

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


rect = Rectangle(10, 5)
```

## Output
<img width="168" height="73" alt="image" src="https://github.com/user-attachments/assets/62aa9863-87d1-4a9c-9c98-0b5e2616318e" />


## Result
Successfully wrote To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.
