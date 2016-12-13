# Scripts
YARP Generator provides various scripts which can be very useful for autonomous compiler testing. For help pass -h option.
### test_sets.txt
Default configuration file, which defines compilers and options used for testing. If you want to add custom compiler to test system, you should edit this file (don't forget to read the help inside!). After you edit it, you should pass spec codename to --target option in other scripts.
### gen_test_makefile.py
This script creates Test_Makefile, basing on input configuration file. You could choose your own configuration file and pass it with -i option.
### run_gen.py
Main testing script. It runs multiple instances of YARP Generator, compiles its output, compares checksums and uses differential testing to judge compilers. If you use custom compiler, you should pass its spec codename (described in test_sets.txt) with --target option.
### rechecker.py
It allows you to recheck previously found errors after compiler changes. It uses blame_opt.py to sort errors, basing on faulty optimization (this feature now support only ICC).