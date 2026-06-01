# FUNCTIONAL-COVERAGE-USING-SYSTEMVERILOG-PG_UVM_LAB

## EXPERIMENT – 4-FUNCTIONAL COVERAGE USING SYSTEMVERILOG
AIM
To study and implement functional coverage using covergroup and coverpoints in SystemVerilog and verify coverage collection using Synopsys VCS.
## SOFTWARE REQUIRED
•	Synopsys VCS 
•	Linux/Ubuntu Environment 
•	Verdi (Optional) 
## THEORY
Functional coverage is used to measure how much functionality of the design has been verified.
SystemVerilog provides:
•	covergroup 
•	coverpoint 
•	bins 
to collect verification coverage information.
Covergroup
A container for coverage specifications.
Coverpoint
Monitors values of variables/signals.
Bins
Stores occurrence counts of specific values or ranges.
## Advantages:
•	Measures verification completeness 
•	Identifies untested scenarios 
•	Improves verification quality 
## PROGRAM
Functional Coverage using Covergroup (exp4.sv)
```
class transaction;

  rand bit [1:0] a;

  // Covergroup
  covergroup cg;

    coverpoint a {

      bins low  = {0};
      bins mid  = {1,2};
      bins high = {3};

    }

  endgroup


  // Constructor
  function new();

    cg = new();

  endfunction

endclass



module test;

  transaction tr;

  initial begin

    tr = new();

    repeat(10) begin

      tr.randomize();

      $display("Random Value of a = %0d", tr.a);

      tr.cg.sample();

    end

    $display("Coverage = %0.2f %%", tr.cg.get_coverage());

    $finish;

  end

endmodule
```
## PROCEDURE
1.	Open Linux terminal. 
2.	Create SystemVerilog file: 
gedit exp4.sv
3.	Save the code. 
4.	Compile with coverage options: 
vcs -sverilog -cm line+cond+tgl+fsm+branch exp4.sv -o simv
5.	Run simulation: 
./simv
6.	Generate coverage report: 
urg -dir simv.vdb
7.	Observe coverage percentage. 
## EXPECTED OUTPUT
Random Value of a = 0
Random Value of a = 2
Random Value of a = 1
Random Value of a = 3

Coverage = 100.00 %
Coverage percentage may vary depending on randomized values.
## RESULT
Thus, functional coverage using covergroup and coverpoint in SystemVerilog was implemented and verified successfully using Synopsys VCS.
## VIVA QUESTIONS
1.	What is functional coverage? 
2.	What is a covergroup? 
3.	What is a coverpoint? 
4.	What are bins in SystemVerilog? 
5.	Why is coverage important in verification? 
6.	What is the use of sample()? 
7.	What is get_coverage()? 
8.	Which simulator is used in this experiment? 
## CONCLUSION
The experiment demonstrated the implementation of functional coverage using SystemVerilog covergroups and coverpoints. Coverage data was successfully collected and verified using Synopsys VCS simulation tool.
