# Welcome to the radio32 wiki!
## Hardware and software radio experiments with [STM32F1 and STM32F4](https://en.wikipedia.org/wiki/STM32) based low cost development boards with the help of [Arduino Core STM32](https://github.com/stm32duino).

Due to the development of Arduino-Core-STM32 it has become really easy to write code and use libraries within the Arduino IDE eco-system, for all of these microcontrollers.

Following development boards are being used for experiments and for comparison. Arduino Nano is used for comparison because some of the original code available online and used in experiments was tested on Nano in the past years. All of these boards can be programmed in Arduino IDE.

![ATMEGA328P-Nano](https://user-images.githubusercontent.com/68821049/109372605-5dcc2280-7878-11eb-9052-f1f1aeb37156.jpg)
![STM32F103C8T6](https://user-images.githubusercontent.com/68821049/109370178-3ae84100-786d-11eb-81c8-2c405ff96eb4.jpg)
![STM32F401CCU6](https://user-images.githubusercontent.com/68821049/109368906-ad0a5700-7868-11eb-8c65-0915436ac734.jpg)
![STM32F411CEU6](https://user-images.githubusercontent.com/68821049/109437820-07d0b980-79f5-11eb-9abb-7e859a7a2554.jpg)
![STM32L432KCU6](https://user-images.githubusercontent.com/68821049/109367968-931b4500-7865-11eb-8bda-b28790b8bae3.jpg) 


STM32F103C8T6 (Blue Pill Dev Board)
[Front]
[Back]


STM32F401CCU6 (Old version of Black Pill Dev Board)
[Front]
[Back]


STM32F411CEU6 (Black Pill Dev Board)
[Front](https://user-images.githubusercontent.com/68821049/109437821-07d0b980-79f5-11eb-9a5a-121d2cc6204e.jpg)
[Back](https://user-images.githubusercontent.com/68821049/109437819-07382300-79f5-11eb-967b-49335ae2c082.jpg)


STM32L432KCU6 (STM32L432 Nucleo-32 Dev Board)
[Front](https://user-images.githubusercontent.com/68821049/109367519-497e2a80-7864-11eb-9a48-c996552152c2.jpg) 
[Back](https://user-images.githubusercontent.com/68821049/109368908-ad0a5700-7868-11eb-8ea8-8fc200b53737.jpg)


Some helpful videos and web sites:
* [https://youtu.be/b1123kz_3MM](https://youtu.be/b1123kz_3MM)
* [https://youtu.be/QCdnO43RBK4](https://youtu.be/QCdnO43RBK4)
* [https://youtu.be/rfBeq-Fu0hc](https://youtu.be/rfBeq-Fu0hc)
* [blue-pill-vs-black-pill-transitioning-from-stm32f103-to-stm32f411](https://hackaday.com/2021/01/20/blue-pill-vs-black-pill-transitioning-from-stm32f103-to-stm32f411)

* [understanding-stm32-naming-conventions](https://www.digikey.com/en/maker/blogs/2020/understanding-stm32-naming-conventions) / [stm32_naming_scheme](https://ziutek.github.io/2018/05/07/stm32_naming_scheme.html)

* **STM32 F 1 03 C 8 T 6**
* [**STM32** - 32 bit][**F** - Foundation series][**1** - ARM Cortex M3][**03** - Line][**C** - 48 Pins][**8** - 64 KB Flash][**T** - LQFP][**6** - -40C to 85C]

* **STM32 F 4 01 C C U 6**
* [**STM32** - 32 bit][**F** - Foundation series][**4** - ARM Cortex M4][**01** - Line][**C** - 48 Pins][**C** - 256 KB Flash][**U** - VFQFPN][**6** - -40C to 85C]

Block diagram of STM32F4 based software defined radio (SDR). Minimal hardware, maximal software functions implemented using STM32F4 built-in floating point unit (FPU) and digital signal processing (DSP) hardware.

![radio32-block-diagram](https://github.com/professor-zia/radio32/raw/main/radio32-block-diagram.png) 