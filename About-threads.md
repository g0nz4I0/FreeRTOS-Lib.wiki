the thread constructor takes in a method, plus the arguments it should take, this is properly documented in the doxygen

just create the threads you need in main. The way the autocomplete suggests you



### **this_thread** namespace

because of the way the FreeRTOS Kernel works functions within this namespace will capture the context in which they are called, the functions available are:

`get_time_reference()` use to get a time reference

`sleep_for(&ref,ms)` use to sleep for the desired ms --> pass the reference obtained above, which will be automatically updated by the FreeRTOS Kernel

Example for toggling a led:

    void toggleLed(DigitalOutput* pin){
     auto ref = rtos::this_thread::get_time_reference();

     while(true){
      pin->toggle();
      rtos::this_thread::sleep_for(&ref,250);
     }
    }


the this_thread namespace also allows for a thread to be notified via an ID that was previously specified in the constructor:

`this_thread::wait_for_notif()`

### ThreadManager

allows to notify a thread via an id:
`rtos::ThreadManager::notify_thread(id)`

also when a thread is created it automatically calls:

 `register_thread(id,thread*)`

and registers itself in the thread manager

