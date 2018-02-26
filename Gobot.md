### Gobot digital io with esp8266

Esp8266 was flashed with Arduino `StandardFirmataWiFi`.
code : [esp8266.go](https://github.com/bgloh/Golang/blob/master/esp8266/esp8266.go)

**code explanation ** <br>
* Connect to wifi TCP server on esp8266
```go
firmataAdaptor := firmata.NewTCPAdaptor("192.168.1.188:3030")
```
* create led, pin and button drivers on Esp8266. led can be controlled either **led** or **direct pin** drivers  <br>
   1.led driver on gpio 2(blue led of esp8266) <br>
```go
led := gpio.NewLedDriver(firmataAdaptor, "2")
```
  2.direct pin driver on gpio 2 (blue led) <br>
```go
pin := gpio.NewDirectPinDriver(firmataAdaptor,"2")
```
 3.button driver on gpio 0 (flash switch of esp8266)
```go
button := gpio.NewButtonDriver(firmataAdaptor, "0")
```

To toglle digital pin, we need to use `closure` in golang. In C, we can use _static_ variable.
```go
func pinToggle(pin *gpio.DirectPinDriver) (toggle func()){
  var i byte =0
  toggle = func(){
    i^=1
    pin.DigitalWrite(i)
  }
  return
}           
```

To periodically perform action, use gobot helper method `gobot.Every()`.
```go
gobot.Every(1000*time.Millisecond, func() {
                // led.Toggle()
                   pin2toggle()                         
                })
```

