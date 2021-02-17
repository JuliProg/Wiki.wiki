# Introduction
Initial invalid blocks are defined as blocks that contain one or more initial invalid bits whose reliability is not guaranteed by manufacturer . The information regarding the initial invalid block(s) is called the initial invalid block information. Devices with initial invalid block(s) have the same quality level as devices with all valid blocks and have the same AC and DC characteristics. An initial invalid block(s) does not affect the performance of valid block(s) because it is isolated from the bit line and the common source line by a select transistor. The system design must be able to mask out the initial invalid block(s) via address mapping.

Different chip manufacturers use different Initiate Invalid Block algorithms. Therefore, when creating a new chip, select the correct algorithm from the following to work properly with faulty blocks.If necessary, the set of available algorithms will be updated (to do this, create an appropriate issue)

***

# InitInvalidBlock_v1
![InitInvalidBlock_v1](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/InitInvalidBlock_v1.jpg)

How to use for example in [K9F1G08U0D](https://github.com/JuliProg/K9F1G08U0D#initial-invalid-block-s)

***
