VeriPy has the capability to auto-generate the code for asynchronous or synchronous reset logic. The user has an option to reset all the bits to 0, 1 or a known value. The reset value has to be mentioned once in one of the assignments as below.

**`&BeginPosedge;`** <br> 
**`&EndPosedge;`**

**`&BeginNegedge;`** <br> 
**`&EndNegedge;`**

# Handling Design with Multiple Clocks/Resets
For a design with multiple clocks, RTL owner can use these commands to change the clock/reset context dynamically through out the code.

# &Clock
**`&Clock   <clock_name>;`**
* The default name is “clk”. 

# &AsyncReset
**`&AsyncReset   <async_reset_name>;`**
* By default, it uses areset_n. 
* Async is the default reset mode.

# &SyncReset
**`&SyncReset   <sync_reset_name>;`**
* By default, it uses reset_n. 

# Async Reset Example
**Input:** 

<img width="500" alt="async_reset_input" src="https://user-images.githubusercontent.com/18280417/193374405-31da9762-d180-47af-993b-367ce6c6a57d.png">

<br> 

**Output:** 

<img width="500" alt="async_reset_output" src="https://user-images.githubusercontent.com/18280417/193374440-c4bf8d92-4c30-4181-a549-5c10e4d5a3cc.png">


# Sync Reset Example

**Input:** 

<img width="500" alt="sync_reset_input" src="https://user-images.githubusercontent.com/18280417/193376085-25019540-ad1d-486f-aa72-6b37e44b2747.png">


<br> 

**Output:** 

<img width="500" alt="sync_reset_output" src="https://user-images.githubusercontent.com/18280417/193376089-94016a00-485c-44f3-af74-faf17614f696.png">

