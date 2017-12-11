# 怎么用adb读取pmic6329寄存器的值
在mt6575上使用mt6329，可以通过如下方式控制pmic 寄存器。
1：进入adb shell
2：通过cd命令进入/sys/devices/platform/mt-pmic
3：读取操作，比如读取bank0的0x17这个寄存器
   输入echo 17>pmic_access_bank0来读取寄存器的值
   输入cat pmic_access_bank0来显示寄存器的值
4：写操作，比如向bank0的0x17这个寄存器写入0x5a
   输入echo 17 5a>pmic_access_bank0
注意：
1：用cat显示的值是十进制的，而输入的寄存器的ID和输入的值都是十六进制的。
也就是说如果写入0b（十六进制的值），读出来是11（十进制的值）
2：每次读取都要输入echo和cat两条命令。
3：在/sys/devices/platform/mt-pmic目录下用ls命令，可以看到很多LDO的标志。
4：使用cat LDO_VSIM_VOLTAGE可以看到此LDO软件设置的输出电压。
5：使用cat LDO_VSIM_STATUS可以看到此LDO软件设置的输出电压。 