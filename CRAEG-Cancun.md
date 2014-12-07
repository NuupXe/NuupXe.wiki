# Cancun Project, Scheduler Mode
if [ "$1" = "P00" ] ; then cd "$CUSTOM"/cancun; ./cancun.sh stop ; exit 1 ; fi
if [ "$1" = "P01" ] ; then cd "$CUSTOM"/cancun; ./cancun.sh start ; exit 1 ; fi

# Cancun Project, Module Mode, General
if [ "$1" = "P1" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m identification ; exit 1 ; fi
if [ "$1" = "P2" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m hour ; exit 1 ; fi
if [ "$1" = "P3" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m date ; exit 1 ; fi
if [ "$1" = "P4" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m weather ; exit 1 ; fi
if [ "$1" = "P5" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m seismology ; exit 1 ; fi
if [ "$1" = "P6" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m stations ; exit 1 ; fi

# Cancun Project, Module Mode, Experimental
if [ "$1" = "P90" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m command ; exit 1 ; fi
if [ "$1" = "P91" ] ; then cd "$CUSTOM"/cancun; python cancun.py -m wolfram ; exit 1 ; fi
