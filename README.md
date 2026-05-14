# led_button_notification
Implemented a FreeRTOS-based multitasking application on an STMicroelectronics STM32F401RE Nucleo Board featuring LED control, push-button triggered task notifications, UART-based runtime logging, and dynamic task management using STM32 HAL and FreeRTOS APIs.
STM32 FreeRTOS LED Notification System with UART Logging

Developed a multitasking embedded application on an STMicroelectronics STM32F401RE Nucleo Board using FreeRTOS and STM32 HAL drivers. The project demonstrates task scheduling, inter-task communication, GPIO handling, UART debugging, and push-button based task control.

Features
Implemented multiple FreeRTOS tasks for:
Yellow LED control
Green LED control
Push-button monitoring
Used FreeRTOS task notifications for lightweight inter-task communication.
Configured UART2 and redirected printf() to UART for real-time debugging and runtime logs.
Implemented dynamic task switching using:
xTaskNotify()
xTaskNotifyWait()
vTaskDelete()
vTaskSuspendAll()
xTaskResumeAll()
Used STM32 HAL GPIO drivers for LED and push-button interfacing.
Added serial debug logs for:
LED activity
Button press detection
Task notifications
Task deletion events
How the Project Works

The application creates three FreeRTOS tasks after system initialization:

1. Yellow LED Task

The yellow LED task:

Toggles the yellow LED every 500 ms
Prints UART log messages continuously
Waits for a task notification from the push-button task

When the push button is pressed:

The yellow LED task receives a notification
Stops its execution
Transfers control to the green LED task
Deletes itself using vTaskDelete()

Example UART logs:

Yellow led toggle
yellow task notify
2. Green LED Task

The green LED task:

Toggles the green LED every 250 ms
Prints runtime logs through UART
Waits for another notification from the push-button task

When the button is pressed again:

The green LED task receives the notification
Stops LED blinking
Deletes itself
Deletes the push-button monitoring task

Example UART logs:

green led toggle
green task notify
3. Push Button Task

The push-button task continuously monitors the GPIO input pin connected to the onboard button.

Functionality:

Detects button presses
Sends task notifications using xTaskNotify()
Controls which LED task receives the notification using a shared task handle

UART debug logs:

Push button started
Button pressed
push button notify
UART Debugging

UART2 is configured at 115200 baud and standard printf() output is redirected to UART using a custom _write() function.

This allows runtime monitoring through a serial terminal such as:

PuTTY
minicom
gtkterm
TeraTerm

Example:

FreeRTOS Started
Yellow led toggle
Button pressed
yellow task notify
green led toggle
Technologies Used
Embedded C
FreeRTOS
STM32 HAL
UART Communication
GPIO Programming
STM32CubeIDE
Learning Outcomes
FreeRTOS task scheduling and synchronization
Task notifications and task lifecycle management
UART-based debugging in embedded systems
GPIO interfacing and button handling
Retargeting printf() to UART
Embedded multitasking design using RTOS concepts
