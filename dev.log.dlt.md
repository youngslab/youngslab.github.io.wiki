

https://at.projects.genivi.org/wiki/display/PROJ/DLT+usage+guide+and+examples



```cpp

DLT_DECLARE_CONTEXT(myContext1);

main(){

/* register application */
DLT_REGISTER_APP("MAPP","Test Application for Logging");

/* register all contexts */
DLT_REGISTER_CONTEXT(myContext1,"TES1","Test Context 1 for Logging");

}
```