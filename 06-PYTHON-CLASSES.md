[Back to main index](README.md)

# Python classes and objects

**Source:** Lab 3.4.6, pp. 1–6



## Task index

- [01 Function with argument](#01-function-with-argument)
- [02 Define class and instantiate](#02-define-class-and-instantiate)
- [03 Complete Location class with multiple objects](#03-complete-location-class-with-multiple-objects)
- [04 Complete Circle class with return and method call](#04-complete-circle-class-with-return-and-method-call)
- [05 Adapt class to calculate area and return values](#05-adapt-class-to-calculate-area-and-return-values)
- [06 Modify instance attributes and compare instances](#06-modify-instance-attributes-and-compare-instances)
- [07 Accept user input in class example](#07-accept-user-input-in-class-example)
- [08 Fix common class errors](#08-fix-common-class-errors)
- [09 Use class attribute and instance attributes](#09-use-class-attribute-and-instance-attributes)
- [10 Store objects in a list and filter by attribute](#10-store-objects-in-a-list-and-filter-by-attribute)
- [11 Return formatted string instead of printing inside method](#11-return-formatted-string-instead-of-printing-inside-method)

## 01 Function with argument

**LAB**

```python
def myCity(city):
    print(f"I live in {city}.")

myCity("Austin")
myCity("Tokyo")
myCity("Salzburg")
```

**Steps / notes:** A standalone function is called by its name.

**Verify / expected:** Three city statements.

## 02 Define class and instantiate

**LAB**

```python
class Location:
    def __init__(self, name, country):
        self.name = name
        self.country = country

loc = Location("Alex", "Singapore")
print(loc.name)
print(loc.country)
print(type(loc))
```

**Steps / notes:** __init__ initializes each instance; self refers to that instance, not the entire class.

**Verify / expected:** Alex, Singapore, class __main__.Location.

## 03 Complete Location class with multiple objects

**LAB**

```python
class Location:
    def __init__(self, name, country):
        self.name = name
        self.country = country

    def myLocation(self):
        print(f"Hi, my name is {self.name} and I live in {self.country}.")

loc1 = Location("Tomas", "Portugal")
loc2 = Location("Ying", "China")
loc3 = Location("Amare", "Kenya")
for loc in [loc1, loc2, loc3]:
    loc.myLocation()
```

**Steps / notes:** Method is attached to instance; self is passed automatically in loc.myLocation().

**Verify / expected:** Three lines, one for each person.

## 04 Complete Circle class with return and method call

**LAB**

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    def circumference(self):
        return 3.14 * self.radius * 2

    def printCircumference(self):
        print(f"Radius {self.radius}: {self.circumference():.2f}")

for radius in (2, 5, 7):
    Circle(radius).printCircumference()
```

**Steps / notes:** Uses lab pi=3.14. self.circumference() calls method from inside another method.

**Verify / expected:** Radius 2: 12.56; 5: 31.40; 7: 43.96.

## 05 Adapt class to calculate area and return values

**EXTENDED**

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return 2 * (self.width + self.height)

r = Rectangle(4, 5)
print(r.area(), r.perimeter())
```

**Steps / notes:** Change attributes and formula to match task.

**Verify / expected:** 20 18

## 06 Modify instance attributes and compare instances

**EXTENDED**

```python
class Device:
    def __init__(self, name, ip):
        self.name = name
        self.ip = ip

    def update_ip(self, ip):
        self.ip = ip

a = Device("R1", "10.0.0.1")
b = Device("R2", "10.0.0.2")
a.update_ip("10.0.1.1")
print(a.ip, b.ip)
```

**Steps / notes:** Each object has independent instance values.

**Verify / expected:** 10.0.1.1 10.0.0.2

## 07 Accept user input in class example

**EXTENDED**

```python
class Student:
    def __init__(self, name, mark):
        self.name = name
        self.mark = mark

    def result(self):
        return "Pass" if self.mark >= 50 else "Fail"

s = Student(input("Name: "), float(input("Mark: ")))
print(s.name, s.result())
```

**Steps / notes:** The threshold is illustrative, not module grading policy.

**Verify / expected:** Mark 60 gives Pass.

## 08 Fix common class errors

**EXTENDED**

**Steps / notes:** TypeError missing positional argument: match constructor parameters. NameError on attribute: use self.name inside method. AttributeError: verify spelling and initialize attribute. Missing self in method definition causes argument count error. Do not indent instantiation inside class/method unless intended.

## 09 Use class attribute and instance attributes

**EXTENDED**

```python
class Device:
    vendor = "Cisco"
    def __init__(self, name):
        self.name = name

a = Device("R1")
b = Device("S1")
print(a.vendor, a.name, b.name)
```

**Steps / notes:** Class attribute shared through class lookup; self.name is instance-specific.

**Verify / expected:** Cisco R1 S1

## 10 Store objects in a list and filter by attribute

**EXTENDED**

```python
class Device:
    def __init__(self, name, kind):
        self.name = name
        self.kind = kind

devices = [Device("R1", "router"), Device("S1", "switch")]
for d in devices:
    if d.kind == "router":
        print(d.name)
```

**Steps / notes:** Combine classes, list iteration and conditions.

**Verify / expected:** R1

## 11 Return formatted string instead of printing inside method

**EXTENDED**

```python
class Location:
    def __init__(self, name, country):
        self.name = name
        self.country = country
    def description(self):
        return f"{self.name} lives in {self.country}"

loc = Location("Alex", "Singapore")
print(loc.description())
```

**Steps / notes:** Returning allows caller to print, save or reuse result.

**Verify / expected:** Alex lives in Singapore
