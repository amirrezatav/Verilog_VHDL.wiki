## SR Flip-Flop with clear and preset 
![](https://i.ibb.co/JjtdbC8/SR.png)

## Truth Table 
![](https://i.ibb.co/QYpMgt5/Truth-Table.png)

## Preset
![](https://i.ibb.co/TtztBVq/Preset.png)

## Clear 
![](https://i.ibb.co/3ThmR2L/Clear.png)

## Verilog Implementation
**[See Here ! ](https://github.com/amirrezatav/Verilog_VHDL/blob/main/RSFF_clear_preset.v)**



            // SR Flip-Flop with  Preset and Clear
            module SRFF (
                out, // Q
                out_, // ~Q
                Set, // S
                Reset,// R
                CLR_,// clear
                PRE_,// Preset
                CLK_ // Clock
            );
                input Set , Reset , PRE_ , CLR_ , CLK_;
                output out , out_ ;
                // Level 1 
                nand(w1,Set,CLK_);
                nand(w2,Reset,CLK_);
                // Level 2 
                nand(out,w1,out_,PRE_);
                nand(out_,w2,out,CLR_);
            endmodule

