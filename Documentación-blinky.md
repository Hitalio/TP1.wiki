![](https://github.com/Hitalio/TP1/blob/master/images/main.PNG)

* gpioWrite recibe gpioMap_t y un bool_t, que indican el led que quiero setear y el estado de este (prendido o apagado), respectivamente.

![](https://github.com/Hitalio/TP1/blob/master/images/gpioWrite.PNG)
 
     gpioMap_t -> tipo enumerativo asociado a la EDU-CIAA-NXP. Le pone nombre a los 62 pines. 
     LEDB -> 42 del gpioMap_t   

     *  Se declaran 5 enteros -> pinNamePort, pinNamePin, func, gpioPort, gpioPin
     *  gpioObtainPinConfig

![](https://github.com/Hitalio/TP1/blob/master/images/gpioObtainPinConfig.PNG)