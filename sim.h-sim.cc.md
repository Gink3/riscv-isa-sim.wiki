# Data structures
The files contain the following data structures (with descriptions):
* **class sim_t**
* **vector<processor_t\*> procs** - vector of pointers to all instantiated processors
* **bool histogram_enabled** - Enables the PC histogram to be logged and printed by spike
* **bool debug** - enables debug mode
* **bool log** - enables saving to a log file
* **const size_t INTERLEAVE**
* **const size_t INSNS_PER_RTC_TICK**
* **const size_t CPU_HZ** - CPU clock speed
# Functions
## sim_t()
## ~sim_t()
## run()
## handle_signal()
## main()
## interactive()