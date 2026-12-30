# require bypass

> [!WARNING]
> **Draft — unresolved placeholders.** `____` and `___` below are gaps that were never filled in. This guide cannot be completed or verified until they are resolved from the binary. It was moved out of the main guides during the 2026-12-30 cleanup. See the [drafts index](../README.md).

string `Cannot require a non-RobloxScript module from a RobloxScript` or `cannot require a non` if you're lazy, first xref:

```asm
.rdata:0000000006F79098 aCannotRequireA db 'Cannot require a non-RobloxScript module from a RobloxScript',0
.rdata:0000000006F79098                                         ; DATA XREF: sub_426F150:loc_4270243↑o
.rdata:0000000006F79098                                         ; .rdata:00000000065C99C0↑o
```

sub_426F150 decompile that

```c
  if ( *(_BYTE *)(v25 + ____) == 0 ) // <-- require bypass  [PLACEHOLDER: offset missing]
  {
    qmemcpy(v149, (const void *)(*(_QWORD *)(a1 + 96) + 48LL), sizeof(v149));
    if ( (sub_1CE6760(a1: v149) & 8) != 0 )
    {
      if ( (*(_BYTE *)(v122 + ___) & 1) == 0 ) // <-- isrobloxscript  [PLACEHOLDER: offset missing]
        sub_4924110(a1: "Cannot require a non-RobloxScript module from a RobloxScript"); // <-- you're here
```

`____` and `___` above are placeholders, not values. Resolve the real offsets in IDA before treating this note as a guide.
