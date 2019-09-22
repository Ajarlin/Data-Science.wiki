# Regular Expressions

Once you have loaded data, you will often need to find certain data.
```python
match = re.match(r"data science", text) //

match = re.ssearch(r"data sciencce", text) //
```

#Ex
Match Rutger's ID's
Rules:
*  Id must have 2-4 alpha characters(eg. adg)
*  Id must have a number [1-5]
*  Id must have rutgers.edu

RegEx: [a-z][2,4][0-9]{1,5}@.*.?rutgers.edu

? == 0 or 1, and try to match to the specific thing, this thing being the .
* anything 0 or more
-------

# 4 Major Data Type
* **Nominal**: Categorical Data, No Ordering
  
  **Example**- Pet: {Dog, Cat, Rabbit}
   
   Operation : = ≠

* **Ordinal**: Categorical Data, with Ordering
  
  **Example**- Rating: {1,2,3,4,5}
   
   Operation : = ≠, ≺,	≻,  ≤,  ≥

* **Interval**: Numerical data, Zero has no fixed meaning 
  
  **Example**- Temperature, Fahrenheit 
   
   Operation : = ≠, ≺,	≻,  ≤,  ≥, +, -

* **Interval**: Numerical data, Zero has special meaning
  
  **Example**- Temperature, Kelvin(absolute Zero)
   
   Operation : = ≠, ≺,	≻,  ≤,  ≥, +, -, ÷

![Statistical Data](https://2.bp.blogspot.com/-IUepWeQ3HDA/VO2LddsPkDI/AAAAAAAACNU/pyoF8xyaYsg/s1600/datatypes.png)