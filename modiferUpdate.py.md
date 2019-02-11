<pre><code>
#!/usr/bin/python

import sys
import json
from collections import OrderedDict
import os.path

if len(sys.argv) < 3:
  print('Requires 2 arguments, modiferFileName & HeroFileName.')
  quit()

inputFile = sys.argv[1]
outputFile = sys.argv[2]
if os.path.isfile(inputFile) == False:
   print(inputFile+' is not a file.')
   quit()
if os.path.isfile(outputFile) == False:
   print(outputFile+' is not a file.')
   quit()

data = {}
with open(outputFile, 'r') as outfile: 
    out = json.load(outfile, object_pairs_hook=OrderedDict)
    #print(json.dumps(out, indent=4))
    print('Character: ' + out['name'])
    with open(inputFile) as json_file:  
        data = json.load(json_file)
        modHero = 0
        for p in data:
            if p['character'] == out['name']:
                print('Found character: ' + out['name'])
                modHero = p
                break
        if modHero == 0:
            print(outputFile + '\'s modifier data was not found.')
            quit()
        # Now that we have found Hero in both files, write data.
        skillOutList = out['skills']
        i = 0
        for skillOut in skillOutList:
            print('Adding to skill '+ skillOut['name'])
            i = i + 1;
            skillName = 'skill_'+str(i)
            if skillName not in modHero:
                break
            skillIn = modHero[skillName]
            if 'modifiers' not in modHero:
                skillOut['modifiers'] = OrderedDict()
            skillOutMod = skillOut['modifiers']
            skillOutMod['attRate'] = skillIn['att_rate']
            skillOutMod['soulBurnAttRate'] = skillIn['soul_burn_att_rate']
            skillOutMod['bonusDmg1Atk'] = skillIn['Bonus_Dmg1_atk%']
            skillOutMod['bonusDmg1Conditions'] = skillIn['Bonus_Dmg1_Conditions']
            skillOutMod['bonusDmg2'] = skillIn['Bonus_Dmg2']
            skillOutMod['bonusDmg2Conditions'] = skillIn['Bonus_Dmg2_Conditions']
            skillOutMod['secondaryScaling'] = skillIn['secondary_scaling']
            skillOutMod['secondaryStat'] = skillIn['secondary_stat']
            skillOutMod['secondaryStatBurn'] = skillIn['secondary_stat_burn']
            skillOutMod['beneficialEffect'] = skillIn['Beneficial_Effect']
            skillOutMod['soulburnBeneficialEffect'] = skillIn['Soulburn_Beneficial_Effect']
            skillOutMod['soulburnSecondaryStat'] = skillIn['Soulburn_Secondary_Stat']
            skillOutMod['mult'] = skillIn['MULT']
            skillOutMod['targets'] = skillIn['targets']
#print(json.dumps(out, indent=4, separators=(',', ': ')))
with open(outputFile, 'w') as outfile: 
    json.dump(out, outfile, indent=4, separators=(',', ': '))
    outfile.write("\n")
</code></pre>