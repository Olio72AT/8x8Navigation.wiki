## 1. Defining the end architecture: 

* Raspberry 3 or 4 with 1 or more GB ram.
> GPS, WLAN and USB on board

* Controller: Mega2560 
> Too less ram, needs extra curcuit to implement either USB or alternative <br>
> No GPS functionality on board <br>

* Odroid: Model open 
> c++ Support <br>
> Matrix support: Extern - [Matrix Shield](https://github.com/codewalkerster/led_matrix_shiled/blob/master/dot_test.c)
   

### Decision: Raspberry either 3 or 4. - Investigation Odroid ongoing

## 2. Programming language:

* C++ preferred
> school project, faster especially for map field calculations
* Python
> bigger libraries available

### Decision: OPEN