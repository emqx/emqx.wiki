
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
`1

2. Also this is happening with goldrush dependency

`==> rel (generate)`
`ERROR: generate failed while processing /Users/jayprakash/Downloads/Projects/erlang/emqtt/rel: {'EXIT',{{badmatch,{error,"goldrush: Application version clash. Multiple directories contain version \"0.1.6\"."}},`
         `[{rebar_reltool,generate,2,`
                         `[{file,"src/rebar_reltool.erl"},{line,53}]},`
          `{rebar_core,run_modules,4,[{file,"src/rebar_core.erl"},{line,490}]},`
          `{rebar_core,execute,6,[{file,"src/rebar_core.erl"},{line,415}]},`
          `{rebar_core,maybe_execute,8,`
                      `[{file,"src/rebar_core.erl"},{line,299}]},`
          `{rebar_core,process_dir1,7,[{file,"src/rebar_core.erl"},{line,258}]},`
          `{rebar_core,process_commands,2,`
                      `[{file,"src/rebar_core.erl"},{line,90}]},`
          `{rebar,main,1,[{file,"src/rebar.erl"},{line,58}]},`
          `{escript,run,2,[{file,"escript.erl"},{line,752}]}]}}`
`make: *** [dist] Error 1`

3. cannot compile emqttd under Chinese folder?

It seems that rebar cannot support Chinese folder name.
