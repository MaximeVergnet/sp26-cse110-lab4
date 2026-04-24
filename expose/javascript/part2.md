1) Output would be '4' since i is declared as var meaning it is in the scope of the function. The loop would run 3 times (prices.length) and would increment one more time at the end
2) output would be 150 since discountPrice was declared as a var and the final value it took in the for loop was 150
3) output would be 150 since finalPrice was declared as a var and the final value it took in the for loop was 150
4) [50, 100, 150] becuase discounted was pushed in that order and it is within the scope of the function
5) Would get a reference error since i was declared in the scope of the for loop and accessed outside
6) Would get a reference error since discountedPrice was declared in the scope of the for loop and accessed outside
7) We would get an output of 150 since finalPrice was declared in the function and accessed in the function so no errors.
8) [50, 100, 150] becuase discounted was pushed in that order and it is within the scope of the function
9) Reference error since i was declared in the scope of the for loop and accessed outside
10) 3 the length was never changed and the length of prices is 3
11) [50, 100, 150] since you can push to a constant array
12) A. student.name
B. student['Grad Year']
C. student.greeting()
D. student['Favorite Teacher'].name
E. student.courseLoad[0]
13) A. '32' + with a string triggers string concatenation.
B. 1 - always forces numeric coercion.
C. 3 null becomes 0 in numeric contexts
D. '3null' + with a string triggers string concatenation.
E. 4 true becomes 1 in numeric operations
F. 0 since false is converted to 0 and null is converted to 0
G. '3undefined' + with a string triggers string concatenation.
H. NaN - forces a numeric coercion and since undefined does not have a numerical value so everything is NaN
14) A. true > forces numeric comparison
B. false Both operands are strings, so JavaScript performs lexicographical comparison
C. true performs type coercion.
D. false checks value AND type
E. false true becomes 1 under ==.
F. true boolean(2) becomes true because any nonzero number is true
15) == does a simple value comparison while === does a value comparison and type comparison (no coercion)
17) output: [2, 4, 6]. the function doSomething simply multiplies the parameter by 2. It is passed to the function modifyArray as callback and is applied to each element in the array
19) 1
4
3
2