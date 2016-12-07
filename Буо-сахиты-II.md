# Буо-сахиты II
* **Категория**: Reverse
* **Стоимость**: 600
* **Автор идеи и реализации**: Алексей Коврижных
* [Репозиторий](https://github.com/HackerDom/qctf-starter-2016/tree/master/tasks/hard-reverse)

## Условие

Буо-сахиты захватили суперкомпьютер LELJC и научили его планировать сетевые атаки на ресурсы других группировок. Оказалось, что, обучаясь, LELJC сгенерировал программу, при некоторых условиях выводящую информацию, компрометирующую группировку. Изучите принцип работы программы и получите нужную нам информацию.

## Решение

```
080480a0 <_start>:
 80480a0:	sub    esp,0x1200
 80480a6:	push   DWORD PTR ds:0x80492a0
 80480ac:	push   0x0
 80480ae:	push   DWORD PTR ds:0x80492a4
 80480b4:	push   0x80480ba
 80480b9:	ret    

080480ba <_jump_block>:
 80480ba:	pusha  
 80480bb:	pushf  
 80480bc:	mov    ebx,DWORD PTR [esp+0x24]
 80480c0:	shl    ebx,0x2
 80480c3:	lea    eax,ds:0x80492a8
 80480c9:	add    ebx,eax
 80480cb:	lea    esi,ds:0x80496ac
 80480d1:	mov    ecx,esi
 80480d3:	add    esi,DWORD PTR [ebx]
 80480d5:	add    ebx,0x4
 80480d8:	add    ecx,DWORD PTR [ebx]
```

Анализируя исполняемый файл, узнаем, что в точке входа на стек помещаются некоторые значения, и управление передается по адресу `0x80480ba (_jump_block)` - можно считать, что это вызов функции `_jump_block` с тремя аргументами.

Функция `_jump_block` сохраняет контекст, затем получает два соседних 32-битных значения из массива по адресу `0x80492a8`. Можно понять, что это массив смещений относительно адреса `0x80496ac`.

```
gdb-peda$ x/256x 0x80492a8
0x80492a8:	0x00000000	0x0000003b	0x00000076	0x000000a5
0x80492b8:	0x000000cf	0x000000fa	0x00000128	0x00000160
0x80492c8:	0x00000198	0x000001c3	0x000001f1	0x0000021f
0x80492d8:	0x00000252	0x0000028a	0x000002ba	0x000002e6
0x80492e8:	0x0000031c	0x00000355	0x0000037f	0x000003aa
0x80492f8:	0x000003d2	0x00000401	0x00000438	0x0000046a
0x8049308:	0x000004a2	0x000004dd	0x0000050d	0x0000053d
0x8049318:	0x0000056d	0x000005ad	0x000005e4	0x0000061c
...
```

Затем, участок памяти по адресу `0x80496ac`, начиная с первого смещения и до второго переносится на стек. Можно понять, что перенесенные данные впоследствии дешифруются с помощью ключа, переданного третьим аргументом. Второй же аргумент - это смещение, которое прибавляется к адресу буфера-приемника на стеке и помещается на стек вместо ключа (`[esp + 0x2c]`). Анализируя эпилог функции `_jump_block`, видно, что первые два аргумента выкидываются со стека и управление передается на посчитанный выше адрес на стеке.

```
80480da:	sub    ecx,esi
80480dc:	mov    DWORD PTR ds:0x8049198,ecx
80480e2:	lea    edi,[esp+0x230]
80480e9:	mov    eax,edi
80480eb:	rep movs BYTE PTR es:[edi],BYTE PTR ds:[esi]
80480ed:	mov    ebx,DWORD PTR [esp+0x28]
80480f1:	add    eax,ebx
80480f3:	mov    ebx,DWORD PTR [esp+0x2c]
80480f7:	mov    DWORD PTR ds:0x8049194,ebx
80480fd:	mov    DWORD PTR [esp+0x2c],eax
8048101:	lea    eax,[esp+0x230]
8048108:	mov    esi,eax
804810a:	mov    edi,eax
804810c:	mov    ecx,DWORD PTR ds:0x8049198
8048112:	shr    ecx,0x2

08048115 <_decrypt>:
8048115:	lods   eax,DWORD PTR ds:[esi]
8048116:	xor    edx,edx
8048118:	mov    ebx,0x80491a0
804811d:	mov    ds:0x804919c,eax
8048122:	and    eax,0xff
8048127:	mov    dl,BYTE PTR [ebx+eax*1]
804812a:	ror    edx,0x8
804812d:	mov    eax,ds:0x804919c
8048132:	shr    eax,0x8
8048135:	and    eax,0xff
804813a:	mov    dl,BYTE PTR [ebx+eax*1]
804813d:	ror    edx,0x8
8048140:	mov    eax,ds:0x804919c
8048145:	shr    eax,0x10
8048148:	and    eax,0xff
804814d:	mov    dl,BYTE PTR [ebx+eax*1]
8048150:	ror    edx,0x8
8048153:	mov    eax,ds:0x804919c
8048158:	shr    eax,0x18
804815b:	and    eax,0xff
8048160:	mov    dl,BYTE PTR [ebx+eax*1]
8048163:	ror    edx,0x8
8048166:	xor    edx,DWORD PTR ds:0x8049194
804816c:	mov    eax,edx
804816e:	mov    edx,DWORD PTR ds:0x804919c
8048174:	xor    DWORD PTR ds:0x8049194,edx
804817a:	ror    DWORD PTR ds:0x8049194,0x3
8048181:	stos   DWORD PTR es:[edi],eax
8048182:	loop   8048115 <_decrypt>
8048184:	popf   
8048185:	popa   
8048186:	pop    DWORD PTR ds:0x8049194
804818c:	pop    DWORD PTR ds:0x8049194
8048192:	ret  
```

Данные дешифруются с помощью применения операции `xor` с ключом с последующим применением некоторой перестановки по адресу `0x80491a0`. Ключ для очередного блока пересчитывается на основе значения текущего зашифрованного блока и операции `ror`. Реализация алгоритма на `Python` будет выглядеть примерно так:

```python
def decrypt(data, key):
    data = bytearray(data)
    key = bytearray(key.to_bytes(4, 'little'))

    for i in range(0, len(data), 4):
        for j in range(4):
            old_val = data[i + j]
            data[i + j] = inv_perm[data[i + j]] ^ key[j]
            key[j] ^= old_val
        key = bytearray(ror(int.from_bytes(key, 'little'), 3).to_bytes(4, 'little'))
    return bytes(data)
```

Первый дешифрованный блок выглядит так:

```
0xffffc040:	mov    DWORD PTR [esp+0x108],0x0
0xffffc04b:	mov    eax,0x3
0xffffc050:	mov    ebx,0x0
0xffffc055:	mov    ecx,esp
0xffffc057:	mov    edx,0x80
0xffffc05c:	push   0xe2765e79
0xffffc061:	push   0x0
0xffffc066:	push   0x3b
0xffffc06b:	push   0x80480ba
0xffffc070:	ret  
```

В конце блока происходит переход к уже известной функции `_jump_block`. Можно предположить, что для целостности программы в конце каждого блока осуществляется такой переход. Пользуясь этим, можно дешифровать все блоки программы.

```python
import capstone


inv_perm = [216, 179, 163,  57,  70,  63, 245,  69, 142, 175, 207, 218,  27,
             29,  17, 146, 111,  67, 194, 252, 211,  20, 107,  15, 122,  78,
              5, 103, 210, 244, 119, 176, 186,  94, 130, 158, 159, 134, 192,
            214,  92, 178,  54,  64,  31,  36, 232, 236, 201,  76, 105, 208,
             37,  45, 169, 135, 240, 117, 139,  99, 193, 189, 234, 183,  68,
            197,  87,  73, 116, 199, 228,  74, 113, 249, 225, 224, 108,   8,
             21,  42,  80, 153, 164,  98, 166, 196,  38, 231,  30,  12,  22,
            133,  65, 132,  60, 195,  44, 102,  97, 144, 106,  46, 202, 217,
            255,  35, 118, 170, 155, 177, 246,  47, 141, 205,  32,   4,   0,
            243, 188, 227, 226, 127, 203,   1, 123,  51,  88,   6, 145, 212,
            104, 206,  91,   3, 204,  86, 151,  49, 239, 125,   7,  39, 150,
             61, 221, 124,  71, 215,  26, 171,  81, 254, 198,  10,  62,  90,
             56, 173, 140, 235, 209,  16,  40,  52, 138, 149, 187, 174, 154,
             79, 120, 237, 109, 112,  24, 101,  55,  95,   9,  41, 219,  77,
             48, 129,  75, 251, 182, 250, 137,  23, 131, 100, 161,  11, 128,
             72, 248,  59, 253, 190,  89,  14,  93, 162,  34, 229, 241, 157,
            136, 223,  43,  33, 143, 160, 233, 168,  19, 220, 184,  50,  53,
            147, 180,  28, 148,  84,  58, 185,  82, 110,  13, 165, 242, 247,
            126, 181, 114,   2, 167,  96,  18, 152,  83,  85, 156, 115, 121,
             66,  25, 172, 222, 200, 213, 230, 238, 191]


def u32(x):
    return int.from_bytes(x, 'little')


def p32(x):
    return x.to_bytes(4, 'little')


def ror(x, n):
    return ((x & ((1 << n) - 1)) << (32 - n)) | ((x & (((1 << (32 - n)) - 1) << n)) >> n)


def decrypt(data, key):
    data = bytearray(data)
    key = bytearray(p32(key))

    for i in range(0, len(data), 4):
        for j in range(4):
            old_val = data[i + j]
            data[i + j] = inv_perm[data[i + j]] ^ key[j]
            key[j] ^= old_val
        key = bytearray(p32(ror(u32(key), 3)))

    return bytes(data)


filename = '0008bec3645fd1f191454149dbee6bc7'
base_addr = 0x08049000
offsets_addr = 0x80492a8 - base_addr
data_addr = 0x80496ac - base_addr
init_block_id_ptr = 0x80492a4 - base_addr
init_block_key_ptr = 0x80492a0 - base_addr

elf = open(filename, 'rb')
mem = elf.read()
elf.close()

init_block_id = u32(mem[init_block_id_ptr:init_block_id_ptr+4])
init_block_key = u32(mem[init_block_key_ptr:init_block_key_ptr+4])

cur_block_id = init_block_id
cur_block_key = init_block_key

cs = capstone.Cs(capstone.CS_ARCH_X86, capstone.CS_MODE_32)
cs.detail = True

while True:
    begin_offset = u32(mem[offsets_addr+4*cur_block_id:offsets_addr+4*(cur_block_id + 1)])
    end_offset = u32(mem[offsets_addr+4*(cur_block_id + 1):offsets_addr+4*(cur_block_id + 2)])
    block = mem[data_addr+begin_offset:data_addr+end_offset]
    block = decrypt(block, cur_block_key)
    # print('Block #{}'.format(cur_block_id))
    last_block = True
    for insn in cs.disasm_lite(block, 0):
        if insn[2] == 'push' and insn[3] == '0x80480ba':
            last_block = False
            cur_addr = insn[0]
            cur_block_id = u32(block[cur_addr-4:cur_addr])
            cur_block_key = u32(block[cur_addr-14:cur_addr-10])
        if insn[2] not in ('push', 'nop', 'ret'):
            # print('{0:#06x} {2} {3}'.format(*insn))
            print('{2} {3}'.format(*insn))
    if last_block:
        break
```

Данный скрипт выведет все инструкции, не связанные с переходами между блоками. В глаза сразу бросается большое количество блоков кода, в которых из буфера берется байт по некоторому смещению `X`, xor'ится со значением в регистре `al`, и сравнивается с некоторой константой `Y`.

```
mov cl, byte ptr [ebx + X]
xor cl, al
cmp cl, Y
```

Нужно понять, какое значение лежит в регистре `al`. Обратим внимание на следующий код:

```
mov eax, 0x1a
xor ebx, ebx
int 0x80
mov dword ptr [esp + 0x100], eax

...
...
...

mov eax, dword ptr [esp + 0x100]
rol eax, 6
xor al, 0x69
```

Вначале идет системный вызов `sys_ptrace` с аргументом `PTRACE_TRACEME`, который позволяет понять, находится ли текущий процесс под отладчиком, и, в идеале (без отладчика), возвращаемое значение должно быть `0`. В таком случае, можно считать что `al = 0x69`. Для получения флага, можно изменить цикл следующим образом:

```python
flag = bytearray(100)
cur_flag_idx = None
while True:
    begin_offset = u32(mem[offsets_addr+4*cur_block_id:offsets_addr+4*(cur_block_id + 1)])
    end_offset = u32(mem[offsets_addr+4*(cur_block_id + 1):offsets_addr+4*(cur_block_id + 2)])
    block = mem[data_addr+begin_offset:data_addr+end_offset]
    block = decrypt(block, cur_block_key)
    last_block = True
    for insn in cs.disasm(block, 0):
        if insn.mnemonic == 'push' and insn.op_str == '0x80480ba':
            last_block = False
            cur_addr = insn.address
            cur_block_id = u32(block[cur_addr-4:cur_addr])
            cur_block_key = u32(block[cur_addr-14:cur_addr-10])
        if insn.mnemonic == 'mov' and insn.operands[0].reg == capstone.x86.X86_REG_CL:
            cur_flag_idx = insn.operands[1].value.mem.disp
        if insn.mnemonic == 'cmp' and insn.operands[0].reg == capstone.x86.X86_REG_CL:
            flag[cur_flag_idx] = insn.operands[1].value.imm ^ 0x69
    if last_block:
        break

print(flag.strip(b'\x00').decode())
```
