Welcome to the UVMF_adder wiki!
# UVMF sequences creation :  
* After write the yaml file , we need to generate the testcase of given DUT. When all testcase is generate the under **UVM_Framework/UVMF_2022.3/my_adder/output/verification_ip/interface_packages/add_in_pkg/src** some sequences is autogenerate which is show in under fig   

![seq1 drawio](https://user-images.githubusercontent.com/110447489/211468162-252b267e-b86d-4fe3-b11f-036c78606abd.png)  
  
* Under the src file we can create the other sequence.
Here we create the **add_in_fixed_sequence.sv**.In this sequence we give the fixed value of input.  

**Code snippet of fixed_sequence**
```
class add_in_fixed_sequence #(
      int add_width = 4
      )
  extends add_in_sequence_base #(
      .add_width(add_width)
      );

  `uvm_object_param_utils( add_in_fixed_sequence #(
                           add_width
                           ))

  // pragma uvmf custom class_item_additional begin
  // pragma uvmf custom class_item_additional end
  
  //*****************************************************************
  function new(string name = "add_in_fixed_sequence");
    super.new(name);
  endfunction: new

  // ****************************************************************************
  // TASK : body()
  // This task is automatically executed when this sequence is started using the 
  // start(sequencerHandle) task.
  //
  task body();
  
      // Construct the transaction
      req=add_in_transaction#(
                .add_width(add_width)
                )::type_id::create("req");
      start_item(req);
      req.a=4;
      req.b=7;
      finish_item(req);
      `uvm_info("SEQ", {"Response:",req.convert2string()},UVM_MEDIUM)

  endtask

endclass: add_in_fixed_sequence

// pragma uvmf custom external begin
// pragma uvmf custom external end
```

* After adding the sequence file in src we need to include all created file in add_in_pkg.sv ,which is located in **UVM_Framework/UVMF_2022.3/adder_yaml/newtest/verification_ip/interface_packages/add_in_pkg/add_in_pkg.sv**.  
We add all the created sequence.sv file under the pragma_begin end in add_in_pkg.sv  

**code snippet of include sequence**
```
 // pragma uvmf custom package_item_additional begin
   `include "src/add_in_fixed_sequence.sv"
   // UVMF_CHANGE_ME : When adding new interface sequences to the src directory
```
