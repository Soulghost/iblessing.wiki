# What's New
## 2020.08.02
1. Add analyzer for sub_XXX, such as wrappers and block invokers. But there are still many problems to be solved:
   - When we simulate a block invoker call, we cannot get the capture list from stack since we are not the real caller.
   - sub_XXX may not have a function signature, so we cannot infer many calls from args.