
1. if 'make generate' error below, please check if there is 'lager' in the parent folder of 'emqtt'. 

`
erylee$ make generate
./rebar generate -f
==> rel (generate)
ERROR: generate failed while processing /Users/erylee/Tmp/emqtt/rel: {'EXIT',{{badmatch,{error,"lager: Application version clash. Multiple directories contains version \"2.0.0\"."}},
         [{rebar_reltool,generate,2,
                         [{file,"src/rebar_reltool.erl"},{line,50}]},
          {rebar_core,run_modules,4,[{file,"src/rebar_core.erl"},{line,405}]},
          {rebar_core,execute,5,[{file,"src/rebar_core.erl"},{line,334}]},
          {rebar_core,process_dir1,6,[{file,"src/rebar_core.erl"},{line,197}]},
          {rebar_core,process_each,5,[{file,"src/rebar_core.erl"},{line,268}]},
          {rebar_core,process_dir1,6,[{file,"src/rebar_core.erl"},{line,173}]},
          {rebar_core,process_commands,2,
                      [{file,"src/rebar_core.erl"},{line,61}]},
          {rebar,main,1,[{file,"src/rebar.erl"},{line,58}]}]}}
make: *** [generate] Error 1
`