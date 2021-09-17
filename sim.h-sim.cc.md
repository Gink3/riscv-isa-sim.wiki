# Data structures
The files contain the following data structures (with descriptions):
* **class sim_t** - "Driver" of the program that launches all the necessary things, and handles coordinating multiple processors
* **vector<processor_t\*> procs** - vector of pointers to all instantiated processors
* **bool histogram_enabled** - Enables the PC histogram to be logged and printed by spike
* **bool debug** - enables debug mode
* **bool log** - enables saving to a log file
* **const size_t <span style="color:red">INTERLEAVE</span>** - Size of memory block
* **const size_t <span style="color:red">INSNS_PER_RTC_TICK</span>** - Instructions per Real Time Clock tick
* **const size_t <span style="color:red">CPU_HZ</span>** - CPU clock speed
# Functions
Functions are all member functions of the sim_t class, which inherits publicly from htif_t and simif_t
## sim_t()
Argument list:
* **const char\* isa** - string specifying the Instruction Set Architecture
* **const char\* priv** - string specifying the privileges
* **const char\* varch** - string specifying the Virtual Architecture
* **size_t _nprocs** - number of processors
* **bool halted**
* **bool real_time_clint**
* **reg_t initrd_start**
* **reg_t initrd_end**
* **const char\* bootargs**
* **reg_t start_pc**
* **std::vector<std::pair<reg_t, mem_t\*>> mems**
* **std::vector<std::pair<reg_t, abstract_device_t\*>> plugin_devices**
* **const std::vector<std::string>& args**
* **const std::vector<int> hartids**
* **const debug_module_config_t &dm_config**
* **const char \*log_path**
* **bool dtb_enabled**
* **const char \*dtb_file**
## ~sim_t()
_No arguments_

Deallocates all processors and debug memory port.
## run()
_No arguments_

## step()
Argument list:
* **size_t n**

## handle_signal()
_No arguments_

Redirects ^C signal to enter debug mode on first press, and exit on second.
## main()
_No arguments_
## interactive()
_No arguments_