VeriPy has the follow plugins that can be called inside a *.psv or *.pv to generate code. User can easily add new functions for different code generation functionality.

# &pipe
This plug-in generates code for different type of pipeline insertion.

**Format:**<br>
**`&Pipe(type, width, in, out);`**

The pipe_type can be the following
* ss - split with stall
* sv - split with valid/data
* svs - split first valid/data then stall
* ssv - split first stall then valid/data

### Split with stall
**`//&Pipe(ss, 32, ss_i, ss_o);`** <br>

`assign set_ss_i_skid_valid = ss_i_valid & !ss_i_skid_valid & ss_o_stall;` <br>
`assign clr_ss_i_skid_valid = ss_i_skid_valid & !ss_o_stall;` <br>
`assign ss_i_skid_valid_nxt = set_ss_i_skid_valid? 1'b1 : clr_ss_i_skid_valid? 1'b0 : ss_i_skid_valid;` <br>

`always_ff @ (posedge clk or negedge arst_n ) begin` <br>
    `if ( !arst_n ) begin` <br>
        `ss_i_skid_valid <= 1'b0;` <br>
    `end` <br>
    `else begin` <br>
        `ss_i_skid_valid <= ss_i_skid_valid_nxt;` <br>
    `end` <br>
`end` <br>

`assign ss_i_stall = ss_i_skid_valid;` <br>

`always_ff @(posedge clk or negedge arst_n ) begin` <br>
    `if ( !arst_n ) begin` <br>
        `ss_i_skid_data <= '0;` <br>
    `end` <br>
    `else if ( set_ss_i_skid_valid ) begin` <br>
        `ss_i_skid_data[31 :0] <= ss_i_data[31 :0];` <br>
    `end` <br>
`end` <br>

`assign ss_o_valid = ss_i_skid_valid ? 1'b1 : ss_i_valid;` <br>
`assign ss_o_data[31 :0] = ss_i_skid_valid ? ss_i_skid_data : ss_i_data;` <br>


### Split with valid/data


### Split first valid/data then stall


### Split first stall then valid/data



<br>

# &Pkg2Assign


<br>

# &Assign2Pkg

<br>

# &fb_enflop
Generates non resettable flop logic with enable.<br>
**Format:**<br>
**&fb_enflop(clk, en, d, q);**

**`//&fb_enflop(clk, lb_we, lb_wdata[3:0], lb_in[3:0])`** <br>
`always_ff @(posedge clk) begin` <br>
    `if (lb_we) begin lb_in[3:0] <= lb_wdata[3:0]; end` <br>
`end` <br>

<br>

# &fb_enflop_rst
Generates resettable flop logic with enable and reset value to 0s.<br>
**Format:** <br>
**&fb_enflop_rst(clk, rst, rstval, en, d, q);<br>**


**`//&fb_enflop_rst(clk, rst_n, lb_rd, lb_raddr, lb_raddr_d)`** <br>
`always_ff @(posedge clk or negedge rst_n) begin` <br>
    `if (~rst_n) begin lb_raddr_d <= '0; end` <br>
    `else if (lb_rd) begin lb_raddr_d <= lb_raddr; end` <br>
`end` <br>


<br>

# &fb_enflop_rs
Generates resettable flop logic with enable and user defined reset value.<br>
**Format:** <br>
`&fb_enflop_rs(clk, rst, en, d, q);<br>`

**`//&fb_enflop_rs(clk, rst_n, 8'b0000_0000, gnt_we, gnt_in[8:0], gnt_d[8:0])`** <br>
`always_ff @(posedge clk or negedge rst_n) begin` <br>
    `if (~rst_n) begin gnt_d[8:0] <= 8'b0000_0000; end` <br>
    `else if (gnt_we) begin gnt_d[8:0] <= gnt_in[8:0]; end` <br>
`end` <br>


# &fsm


<br>
