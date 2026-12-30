# YARA notes (draft)

> [!WARNING]
> **Draft — incomplete and unverified.** This page was moved out of the main guides during the 2026-12-30 cleanup because the author described it as unfinished. It contains no verified offset table and has not been checked against the current Roblox build. See the [drafts index](../README.md).

hi this is cool bc theres not much info on yara apparently so yeah lmao, names are not mine so dont blame me

# kYara

string `TS::Step` first xref decompile

scroll down in that function until you see string `RSL PANIC: %s\n", "Condition failed: s.owned()` and stop scrolling

```c
  if ( v8 )
  {
    if ( *(_BYTE *)(v1 + 264) != 0 )
      sub_34BACC0();
    *(_QWORD *)(v1 + 88) = *(_QWORD *)(v1 + 152);
    if ( v5 == 1 )
    {
      v19 = *(_QWORD *)sub_4F98210(a1: v140);
      *(_QWORD *)(v1 + 96) = v19;
    }
    else
    {
      *(double *)(v1 + 96) = *(double *)(v1 + 104) * 0.001 + *(double *)(v1 + 152);
      v19 = *(_QWORD *)sub_4F98210(a1: v141);
    }
    *(_QWORD *)(v1 + 152) = v19;
    *(double *)(v1 + 112) = sub_4F97ED0();
    v185[0] = dword_86DBEE0;
    v185[1] = dword_86DBEC8;
    v185[2] = dword_86DBEB0;
    v185[3] = dword_86DBE98;
    for ( i = 0; i < 4; ++i )
    {
      v21 = -1;
      if ( (int)v185[i] >= 0 )
        v21 = (int)v185[i];
      if ( sub_8970(a1: (unsigned int)i) != v21 )
        sub_88F0(a1: (unsigned int)i, a2: v21);
    }
  }
  if ( *(_BYTE *)(v1 + 376) != 0 )
    *(_QWORD *)(v1 + 352) = *(_QWORD *)(v1 + 360);
  v127 = *(_DWORD *)v1;
  v22 = v159;
  if ( (v159 & 1) == 0 )
  {
    v115 = _acrt_iob_func(Ix: 2u);
    fwprintf(Stream: v115, Format: "RSL PANIC: %s\n", "Condition failed: s.owned()");
    terminate();
  }
  v159 &= ~1uLL;
  v23 = (volatile signed __int64 *)(v22 & 0xFFFFFFFFFFFFFFFEuLL);
  v24 = 1;
  if ( *v23 != 3 || _InterlockedCompareExchange64(v23, 1, 3) != 3 )
```

you need to look UP from that string for 4 dwords (or they can be something else) and from here look even more up until you see

```c
      {
        v17 = v17 - 9.223372036854776e18;
        if ( v17 < 9.223372036854776e18 )
          v18 = 0x8000000000000000uLL;
      }
      v6 = v14 + v18 + (__int64)v17;
    }
    *(_QWORD *)(v1 + 168) = v6;
  }
  if ( v8 )
  {
    if ( *(_BYTE *)(v1 + 264) != 0 )
      sub_34BBDD0();
    *(_QWORD *)(v1 + 88) = *(_QWORD *)(v1 + 152);
    if ( v5 == 1 )
```

the numbers are great anchors, under those there will be two if statements and then under (v1 + 264) != 0 ) that sub is the kYara

# kYaraIn

string `PreRender` second xref will be it

# kPkt

string `1kfree_time` first xref decomp

```c
          v15[0] = *(_QWORD *)(a2 + 8);
          v15[1] = "1kfree_time";
          sub_35148B0(a1: a2 + 16, a2, a3: v15, a4: &v17);
        }
      }
      *v6 = 0;
      *(_QWORD *)(v13.m128i_i64[0] + 147600) = 0;
      *(_QWORD *)(v13.m128i_i64[0] + 147584) = 0;
      *(_QWORD *)(v13.m128i_i64[0] + 147592) = 0;
      *(_QWORD *)(v13.m128i_i64[0] + 147608) = 0;
    }
    else
    {
      sub_3537410(a1: v13.m128i_i64[0] + 147576, a2, a3: v3, a4: a1);
    }
  }
  if ( v13.m128i_i64[1] != 0 )
    std::_Ref_count_base::_Decref(this: (std::_Ref_count_base *)v13.m128i_i64[1]);
```

so that sub_ in else block is kPkt

# kIdJson

string `Unable to download sound data` first xref is it
