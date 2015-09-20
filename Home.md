Welcome to the EcmaOS wiki!

Windows compiler will compile runtime (written in iks) into intermediate language.
Windows jitter will translate intermediate language into assembly code

Iks runtime with jitter will run other programs written in intermediate language 

Intermediate language

    nop

    add
    sub
    mul
    div

    br
    br.true
    call <uint32 metadatatoken>

    newobj

    ldelem <uint32 index>
    stelem <uint32 index>

    ldnull

    ldarg <uint16 index>
    starg <uint16 index>
    ldloc <uint16 index>
    stloc <uint16 index>
    ldfld <uint32 metadtatoken> 
    stfld <uint32 metadtatoken> 

[[Iks Language Grammar]]