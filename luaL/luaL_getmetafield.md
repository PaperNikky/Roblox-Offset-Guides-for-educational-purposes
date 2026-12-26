# luaL_getmetafield

search for string `cannot change a protected metatable`, first xref decompile:

```c
  if ( (unsigned int)sub_24D3A30(a1, a2: 1, a3: "__metatable") != 0 ) // <-- the offset 
    sub_24D10D0(a1, a2: "cannot change a protected metatable"); // <-- you're there
```

so the offset is sub_24D3A30

<details>

<summary><b>verify</b></summary>

called with 3 args, if returned thing is incorrect errors with cannot change a protected metatable yeah uhh thats all 
  
</details>
