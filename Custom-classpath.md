Some tests may need to large amounts of libraries. it leads to time consuming for preparing test.  
If you want to avoid this, you can distribute libraries to agent machine manually before running the test.  
until now, you must put them in `lib` folder that unzipped downloaded agent archive. it was a very limited option so we decided to provide a way to add classpath on worker process.

let's see how to add `common-lang3-3-10.jar` library to classpath

1. place library in path you want on agent machine.
   
   <img width="485" src="assets/custom-classpath-1.png">

2. Open `agent.conf` file and edit `agent.jvm.classpath` option.

   - `agent.conf` file is located in your agent home path.
   - Restart agent for take effect to option.

   <img width="680" style="margin-top: 30px; display: block;" src="assets/custom-classpath-2.png">

3. Result

   - Before setting
      - Not find library in test script.

      <img width="1000" src="assets/custom-classpath-3.png">

   - After setting

      <img width="1000" src="assets/custom-classpath-4.png">




