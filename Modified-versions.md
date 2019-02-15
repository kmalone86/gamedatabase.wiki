
<pre><code>

  print('          value "valueName"            -Value for path')
  print('          var  "varType" "path..." varEnd')
  print('               (special var keywords)')

        if command == 'fromFile':
            print(fromFileName)
            with open(fromFileName, 'r') as fromfile: 
                fromJson = json.load(fromfile, object_pairs_hook=OrderedDict)
                prevVar = replacePathVariables(fileName,inJson,ast.literal_eval(prevVar))
                print(prevVar)
                newVar = replacePathVariables(fromFileName,fromJson,ast.literal_eval(newVar))
                print(newVar)
                for ilist in fromJson:
                    print(ilist)
                prevVar = findVarValue(fromJson, prevVar)
                if prevVar is None:
                    print(fileName+' failed to find values in '+fromFileName)
                    continue
                print(preVar)
                newVar = findVarValue(inJson, newVar)
                print(newVar)
                #newVar = prevVar
                print(prevVar)
            continue


./jsonAct.py set all chc 1
./jsonAct.py set all chd 1
./jsonAct.py set all eff 1
./jsonAct.py set all efr 1
./jsonAct.py set all dac 1

def covToFloat(jsonData, var):
    if isinstance(jsonData[var], float):
        return
    jsonData[var] = float(jsonData[var])/100


            elif command == 'set':
                covTodecial(dictVar['jsonData'], newVar)
                #dictVar['jsonData'][newVar] = ast.literal_eval(value)
</code></pre>


Heavily modified version that converted 5star stats to awakened version
<pre><code>
#!/usr/bin/python3

import sys
import json
import collections
from collections import OrderedDict
import os.path
import ast
import itertools

def displayHelp():
  print('')
  print('    HELP')
  print('------------')
  print('Arguments:  ')
  print('Flags:')
  print('-print       Will print expected json output.')
  print('-printPath   Will print path.')
  print('-onlyPrint   Will print expected json output, but not write to file.')
  print('-none        Do nothing, for testing.')
  print('Commands:')
  print('insert  "fileName" "prevVariable" "insertVariable"')
  print('replace "fileName" "prevVariable" "newVariable"')
  print('delete  "fileName" "deleteVariable"')
  print('set     "fileName" "variable" "value"')
  print('copy    "fileName" "fromVariable" "toVariable"')
  print('move    "fileName" "variable" "indexNumber"')
  print('add     "fileName" "variable"')
  print('print   "fileName" "variable"')
  print('')
  print('"fileName":all = preform action on all .json')
  print('"value" Value is taken liternally, use \\" for strings.')
  print('')
  print('Optional:')
  print('path=[]   Will scope search to only path.')
  print('          * = wild card, so [\'*\'] for all or [\'item\':1, \'*\']')
  print('              [\'item\':1, \'*\']   [\'dict\':*, \'*\']')
  print('              Recommend using -printPath to see value.')
  print('')
  quit()
if len(sys.argv) < 2:
  displayHelp()

fileName = ''
prevVar = ''
newVar = ''
value = ''
searchVar = ''

writeOutput = True
printOutput = False
printPath = False

cmdIndex = 1
while sys.argv[cmdIndex].startswith('-'):
    if sys.argv[cmdIndex] == '-print':
        printOutput = True
    if sys.argv[cmdIndex] == '-printPath':
        printPath = True
    elif sys.argv[cmdIndex] == '-onlyPrint':
        writeOutput = False
        printOutput = True
    elif sys.argv[cmdIndex] == '-none':
        writeOutput = False
        printOutput = False
    cmdIndex = cmdIndex + 1
    if len(sys.argv) < cmdIndex:
        displayHelp()

command = sys.argv[cmdIndex]
if command == 'insert':
    if len(sys.argv) < cmdIndex+1+3:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    newVar = sys.argv[cmdIndex+3]
    searchVar = prevVar
elif command == 'replace':
    if len(sys.argv) < cmdIndex+1+3:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    newVar = sys.argv[cmdIndex+3]
    searchVar = prevVar
elif command == 'delete':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    searchVar = newVar
elif command == 'set':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    value = sys.argv[cmdIndex+3]
    searchVar = newVar
elif command == 'copy':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    newVar = sys.argv[cmdIndex+3]
    searchVar = prevVar
elif command == 'move':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    value = int(sys.argv[cmdIndex+3])
    searchVar = newVar
elif command == 'add':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    searchVar = prevVar
elif command == 'print':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    searchVar = newVar
    writeOutput = False
    cmdIndex += 2
else:
  displayHelp()

path = None

while(cmdIndex < len(sys.argv)):
    if sys.argv[cmdIndex].startswith('path='):
        path = ast.literal_eval(sys.argv[cmdIndex][5:])
    cmdIndex += 1

# Create a list of all variables that match searchVar
def findDictWithVar(jsonData, searchVar, path):
    dictList = []
    index = 0
    for var in jsonData:
        if var == searchVar:
            dictList = dictList+[{'jsonData':jsonData, 'path':path}]
        elif isinstance(var, collections.Mapping):
            ret = findDictWithVar(var, searchVar, path+['item:'+str(index)])
            if ret != []:
                dictList = dictList+ret
        elif isinstance(jsonData[var], collections.Mapping):
            ret = findDictWithVar(jsonData[var], searchVar, path+['dict:'+var])
            if ret != []:
                dictList = dictList+ret
        elif isinstance(jsonData[var], list):
            if len(jsonData[var]) == 0:
                continue;
            if isinstance(jsonData[var][0], collections.Mapping) == False:
                continue;
            ret = findDictWithVar(jsonData[var], searchVar, path+['list:'+var])
            if ret != []:
                dictList = dictList+ret
        index = index + 1
    return dictList

# Insert variable into directory
def insertDictVar(jsonData, prevVarName, newVarName):
    for _ in range(len(jsonData)):
        k, v = jsonData.popitem(False)
        jsonData[k] = v
        if prevVarName == k:
            jsonData[newVarName] = ''

# Delete a variable from directory
def deleteDictVar(jsonData, delVar):
    if delVar not in jsonData:
        return
    jsonData.move_to_end(delVar)
    jsonData.popitem()

# Rename a variable in directory
def renameDictVar(jsonData, oldName, newName):
    for _ in range(len(jsonData)):
        k, v = jsonData.popitem(False)
        jsonData[newName if oldName == k else k] = v

# Move to index
def moveDictVar(jsonData, name, moveIndex):
    # Remove moving data
    jsonData.move_to_end(name)
    mvName, mvVal = jsonData.popitem(True)
    added = False
    # Copy into new data
    tmpData = OrderedDict()
    index = 0
    for _ in range(len(jsonData)):
        k, v = jsonData.popitem(False)
        # When hit needed index, insert it and continue to insert the rest.
        if moveIndex == index:
            tmpData[mvName] = mvVal
            added = True
        tmpData[k] = v
        index = index + 1
    if added == False:
        tmpData[mvName] = mvVal
    jsonData.update(tmpData)

# Write json into file
def writeJson(outputFile, jsonData):
    with open(outputFile, 'w') as outfile: 
        json.dump(jsonData, outfile, indent=4, separators=(',', ': '), ensure_ascii=False)
        outfile.write("\n")
        
# Print json to screen
def printJson(jsonData):
    print(json.dumps(jsonData, indent=4, separators=(',', ': '), ensure_ascii=False))

# Get list of all json files
def getAllJsonFiles(dir):
    allFiles = os.listdir(dir)
    jsonFiles = []
    for fileName in allFiles:
        if fileName.endswith('.json'):
            if 'TEMPLATE'.lower() in fileName.lower():
                continue
            jsonFiles = jsonFiles + [fileName]
    return jsonFiles

if fileName == 'all':
    fileList = getAllJsonFiles('.')
else:
    if os.path.isfile(fileName) == False:
        print(fileName+' is not a file.')
        quit()
    fileList = [fileName]

# Convert path to type, value
def convertPath(pathStr):
    pathType = ''
    pathValue = ''
    if pathStr.startswith('dict:'):
        pathType = 'dict'
        pathValue = pathStr[5:]
    elif pathStr.startswith('item:'):
        pathType = 'item'
        pathValue = pathStr[5:]
    elif pathStr.startswith('list:'):
        pathType = 'list'
        pathValue = pathStr[5:]
    else:
        pathType = ''
        pathValue = pathStr
    return pathType,pathValue

# Check if paths match, * values means all match
def matchPath(pathA, pathB):
    if inHop == searchHop:
        return True
    pathTypeA,pathValueA = convertPath(pathA)
    pathTypeB,pathValueB = convertPath(pathB)
    if pathTypeA == pathTypeB and (pathValueA == '*' or pathValueB == '*'):
        return True
    if pathTypeA == '' and pathValueA == '*':
        return True
    if pathTypeB == '' and pathValueB == '*':
        return True
    return False


addTmpJson = {}
  
# Main
for fileName in fileList:
    if fileName == 'nilgal.json':
        continue
    with open(fileName, 'r') as infile: 
        inJson = json.load(infile, object_pairs_hook=OrderedDict)
        dictList = findDictWithVar(inJson, searchVar, [])
        if len(dictList) <= 0:
            print(searchVar+' was not found in '+fileName+'.')
        tempVariable = 0
        tempVariable2 = 0
        for dictVar in dictList:
            # If path variable is set, only process when path matches
            if path is not None and path != dictVar['path'] and path != ['*']:
                if len(path) > len(dictVar['path']):
                    continue
                match = True
                for inHop,searchHop in zip(path,dictVar['path']):
                    if matchPath(inHop, searchHop) == False:
                        match = False
                if len(path) != len(dictVar['path']):
                    if len(path) == 0 or inHop != '*':
                        match = False
                if match == False:
                    continue
            if printPath:
                print('Path: '+str(dictVar['path']))
            if command == 'insert':
                insertDictVar(dictVar['jsonData'], prevVar, newVar)
            elif command == 'replace':
                renameDictVar(dictVar['jsonData'], prevVar, newVar)
            elif command == 'delete':
                deleteDictVar(dictVar['jsonData'], newVar)
            elif command == 'set':
                dictVar['jsonData'][newVar] = ast.literal_eval(value)
            elif command == 'copy':
                dictVar['jsonData'][newVar] = dictVar['jsonData'][prevVar]
            elif command == 'move':
                moveDictVar(dictVar['jsonData'], newVar, value)
            elif command == 'add':
                #print(type(dictVar['jsonData'][prevVar]))
                #print(dictVar['jsonData'][prevVar])
                #print(fileName)
                if dictVar['path'][0] != 'list:awakening':
                    continue
                elif dictVar['path'][1] == 'item:5':
                    continue
                
                if isinstance(dictVar['jsonData'][prevVar], str):
                  try:
                    dictVar['jsonData'][prevVar] = int(dictVar['jsonData'][prevVar])
                  except ValueError:
                    dictVar['jsonData'][prevVar] = float(dictVar['jsonData'][prevVar])
                if isinstance(dictVar['jsonData'][prevVar], int):
                    tempVariable2 += dictVar['jsonData'][prevVar]
                else:
                    if dictVar['jsonData'][prevVar].is_integer():
                      tempVariable2 += dictVar['jsonData'][prevVar]
                    else:
                      tempVariable += dictVar['jsonData'][prevVar]
            elif command == 'print':
                print(dictVar['jsonData'][newVar])
            else:
                continue
            if writeOutput:
                writeJson(fileName, inJson)
            if printOutput:
                printJson(inJson)
        if command == 'add':
            if prevVar == 'chc' or prevVar == 'chd' or prevVar == 'eff' or prevVar == 'efr' or prevVar == 'dac':
              tempVariable2 += int(tempVariable*100)
              tempVariable = 0
            tempVariable  += 1
            #print(fileName+' '+prevVar+' Mult:'+str(tempVariable)+' Add:'+str(tempVariable2))
            dictList = findDictWithVar(inJson, 'lv50FiveStarFullyAwakened', [])
            for dictVar in dictList:
              if tempVariable == 0:
                break
              oldV = dictVar['jsonData']['lv50FiveStarFullyAwakened'][prevVar]
              dictVar['jsonData']['lv50FiveStarFullyAwakened'][prevVar] *= tempVariable
              dictVar['jsonData']['lv50FiveStarFullyAwakened'][prevVar] += tempVariable2
              dictVar['jsonData']['lv50FiveStarFullyAwakened'][prevVar] = \
               int(dictVar['jsonData']['lv50FiveStarFullyAwakened'][prevVar])
              #print(str(oldV)+' -> '+str(dictVar['jsonData']['lv50FiveStarFullyAwakened'][prevVar]))
              break
            writeJson(fileName, inJson)
                
            #saddTmpJson
</code></pre>