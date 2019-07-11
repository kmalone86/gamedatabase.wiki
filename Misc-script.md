<pre><code>
#!/usr/bin/python3

import sys
import collections
from collections import OrderedDict
import binascii

inFileName = "skill_player.db"
numGet = 1

argKey = []
cmdIndex = 1
while cmdIndex < len(sys.argv):
    argKey.append(hex(int(sys.argv[cmdIndex], 16)))
    cmdIndex = cmdIndex + 1
print('key='+str(argKey))

def runDecode(fileName, key):
    i = 0
    decode = []
    with open(fileName, 'rb') as file:
        while True:
            ch = file.read(1).hex()
            if not ch:
                break
            ch = hex(int(ch,16) ^ int(key[i],16))
            ch = int(ch, 0)
            if ch >= 128:
                decode = []
                #print("Invalid character")
                break
            decode.append(chr(ch))
            i = i + 1
            if i >= len(key):
                i = 0

        if decode != []:
            print('--------------------')
            print('Key='+str(key))
            print('--------------------')
            print(str(decode))
            str1 = ""
            print(str1.join(decode))
            print('--------------------')
            print('Key='+str(key))
            print('--------------------')
            return 1
        return 0

def nextKey(key, length):
    if len(key) == 0:
        key.append('00')
    elif key[length-1] == 'ff':
        key[length-1] = '00'
        if length == 1:
            key.append('00')
        else:
            key = nextKey(key, length-1)
    else:
        key[length-1] = format(int(key[length-1], 16)+1, 'x')
        if len(key[length-1]) == 1:
            key[length-1] = '0'+key[length-1]
    return key

if not argKey:
    argKey = nextKey(argKey, len(argKey))

count = 0
found = 0
while found == 0:
    count = count +1
    if count >= 1000000:
        print('Currently at '+str(argKey))
        count = 0
    ret = runDecode(inFileName, argKey)
    if ret == 1:
        break
    if numGet != 0:
        if numGet == 1:
            break
        numGet = numGet - 1
    argKey = nextKey(argKey, len(argKey))
    if len(argKey) > 64:
        print("Too Long")
        break
#while len(argKey) == 2:
#    argKey = nextKey(argKey, len(argKey))
#    print( str(argKey) )
#key = []
#key = nextKey(
#print( str(nextKey(['ff', 'ff'], 2)) )
</code></pre>