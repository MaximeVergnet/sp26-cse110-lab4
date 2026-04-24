1) values added: 20
2) final result: 20
3) You should not use var because even though it was declared in the if block, it is still within the scope of the function which can lead to unwanted behavior
4) values added: 20
5) we would get an reference error since let is only defined within the scope of the if statement
6) we would get an type error since we are trying to reassign the value of result at line 7
7) we would get an reference error since const result was only declared in the if statement