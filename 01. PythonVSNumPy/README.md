# NumPy vs Pure Python: A 3.3x SpeedUp

I just benchmarked calculating mean, median, and mode on 10,000 numbers:

- **Pure Python:** 0.141 seconds  
- **NumPy:** 0.043 seconds  
- **Speedup:** 3.3x  

"But wait... isn't NumPy just Python too?" Actually, I was surprised: shouldn't pure Python be faster since NumPy is built on top of Python?  
Then I searched for why this actually happened and what's going on under the hood.

That means: 
1. Implementing from scratch takes more time to write code
2. Implementing from scratch takes more time to execute code


Here's what's actually happening under the hood:

1️⃣ **VECTORIZATION**  
- Pure Python: Loops through each element (interpreter overhead)  
- NumPy: C-compiled operations on entire arrays  

2️⃣ **MEMORY EFFICIENCY**  
- Python lists: Scattered pointers across memory  
- NumPy arrays: Contiguous blocks → cache-friendly  

3️⃣ **ZERO TYPE OVERHEAD**  
- Python: Type-checks every element, every operation  
- NumPy: Homogeneous arrays → check once  

4️⃣ **CPU-LEVEL OPTIMIZATION**  
- NumPy leverages SIMD instructions (process multiple numbers simultaneously)  


![alt text](image.png)


#Python #DataScience #Performance #NumPy #Programming