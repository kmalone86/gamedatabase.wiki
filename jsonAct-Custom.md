
<pre><code>
def calcMod(val1, val2, rnd):
  name1 = None
  name2 = None
  if str(val1)[0].isdigit():
    values1 = val1
  else:
    findStart = str(val1).split('[')
    name1 = findStart[0]
    values1 = ast.literal_eval('['+findStart[1])
  if str(val2)[0].isdigit():
    values2 = val2
  else:
    findStart = str(val2).split('[')
    name2 = findStart[0]
    values2 = ast.literal_eval('['+findStart[1])

  if name1 is None:
    if name2 is None:
      newVal = round(val1 * val2, rnd)
    else:
      newVal = name2+'['
      count2 = 0
      for item in values2:
        if count2 is not 0:
          newVal += ', '
        newVal += str(round(val1 * item, rnd))
        count2 += 1
      newVal += ']'
  else:
    if name2 is None:
      newVal = name1+'['
      count1 = 0
      for item in values1:
        if count1 is not 0:
          newVal += ', '
        newVal += str(round(item * val2, rnd))
        count1 += 1
      newVal += ']'
    else:
      newVal = name1+'['
      count1 = 0
      for item1 in values1:
        if count1 is not 0:
          newVal += ', '
        newVal += name2+'['
        count2 = 0
        for item2 in values2:
          if count2 is not 0:
            newVal += ', '
          newVal += str(round(item1 * item2, rnd))
          count2 += 1
        newVal += ']'
        count1 += 1
      newVal += ']'

  return newVal

def specialVal(info, item, rnd, constVal, constSb):
  return None
def specialSimp(info, item, rnd, constVal, constSb):
  if info['fileName'] == 'cidd.json' and \
     str(item['multiplier']) == ' * hero_atk' and \
     info['skillName'] == 'Relentless Strike':
    cidd = calcMod(item['value'],constVal,rnd)
    cidd = cidd.split('[')
    cidd1 = cidd[2].split(',')[0]
    cidd2 = cidd[3].split(', ')[1].split(']')[0]
    ret = '(S2Active['+cidd1+', '+cidd2+'] * hero_atk)'
    return ret
  return None
def specialSb(info, item, rnd, constVal, constSb):
  return None
def specialSimpSb(info, item, rnd, constVal, constSb):
  if info['fileName'] == 'cidd.json' and \
     str(item['multiplier']) == ' * hero_atk' and \
     info['skillName'] == 'Relentless Strike':
    cidd = calcMod(item['soulburn'],constVal,rnd)
    cidd = cidd.split('[')
    cidd1 = cidd[2].split(',')[0]
    cidd2 = cidd[3].split(', ')[1].split(']')[0]
    ret = '(S2Active['+cidd1+', '+cidd2+'] * hero_atk)'
    return ret
  return None

def constructModString(info, cur, group, sep, rnd, constVal, constSb):
  descr  = cur[0]
  value  = cur[1]
  simp   = cur[2]
  sb     = cur[3]
  simpSb = cur[4]
  count = 0
  for item in group:
    if count is not 0:
      descr += sep; value += sep; simp += sep; sb += sep; simpSb += sep
    descr+=item['description']
    start = ''
    end = ''
    if item['multiplier'] is not None:
      start ='('
      end = str(item['multiplier'])+')'
    if specialVal(info, item, rnd, constVal, constSb) is not None:
      value += specialVal(info, item, rnd, constVal, constSb)
    else:
      value+=start+str(item['value'])+end
    if specialSimp(info, item, rnd, constVal, constSb) is not None:
      simp += specialSimp(info, item, rnd, constVal, constSb)
    else:
      simp+=start+str(calcMod(item['value'],constVal,rnd))+end
    if specialSb(info, item, rnd, constVal, constSb) is not None:
      sb += specialSb(info, item, rnd, constVal, constSb)
    else:
      sb+=start+str(item['soulburn'])+end
    if specialSimpSb(info, item, rnd, constVal, constSb) is not None:
      simpSb += specialSimpSb(info, item, rnd, constVal, constSb)
    else:
      simpSb+=start+str(calcMod(item['soulburn'],constSb,rnd))+end
    count+=1
  return descr,value,simp,sb,simpSb

def updateMod(fileName, dictVar):
  skillJson = dictVar['jsonData']
  modList = []
  for mod in skillJson["damageModifiers"]:
    tmp = {}
    for item in mod:
      tmp[item] = mod[item]
    modList.append(tmp)

  info = {}
  addGroup = []
  multiGroup = []
  constGroup = []
  flatGroup = []
  otherGroup = []

  info['fileName'] = str(fileName)
  info['skillName'] = str(skillJson['name'])
  
  for mod in modList:
    groupSwitcher = {
      'pow': [constGroup, 'pow!', None, True],
      'atk_rate': [addGroup, 'atk_rate', 'hero_atk', False],
      'ally_atk_rate': [addGroup, 'ally_atk_rate', 'ally_atk', False],
      'def_rate': [addGroup, 'def_rate', 'hero_def', False],
      'hp_rate': [addGroup, 'hp_rate', 'hero_hp', False],
      'spd_rate': [multiGroup, 'spd_rate', 'hero_spd', False],
      'skill_dmg_rate': [multiGroup, 'skill_dmg_rate', 'hero_special_count', \
                         False],
      'self_hp_current_rate': [multiGroup, 'self_hp_current_rate', \
                               'hero_hp_remaining_percent', False],
      'target_hp_missing_rate': [multiGroup, 'target_hp_missing_rate', \
                                 'target_hp_lost_percent', False],
      'self_hp_missing_rate': [multiGroup, 'self_hp_missing_rate', \
                               'hero_hp_lost_percent', False],
      'skill_dmg_list': [multiGroup, 'skill_dmg_list', None, True],
      'target_hp_rate': [addGroup, 'target_hp_rate', 'target_hp', False],
      'self_hp_missing_value': [flatGroup, 'self_hp_missing_value', \
                                'hero_hp_lost_value', False],
      'crit_dmg_rate':[otherGroup, 'crit_dmg_rate', None, False],
      'target_spd_rate': [multiGroup, 'target_spd_rate', 'target_spd', False],
      'target_buff_rate': [multiGroup, 'target_buff_rate', \
                           'target_buffs', True],
      'target_debuff_rate': [multiGroup, 'target_debuff_rate', \
                             'target_debuffs', True],
      'targets_rate': [multiGroup, 'targets_rate', \
                       'num_targets', True],
      }
    
    group = groupSwitcher.get(mod['name'])
    if group is None:
      print('Failed on type '+mod['name'])
      print(str(dictVar))
      quit()
    if group[2] is not None:
      modDescr = '('+group[1]+' * '+group[2]+')'
    else:
      modDescr = group[1]
    if mod['value'] == 0 and mod['soulburn'] == 0:
      continue
    group[2] = ' * '+str(group[2])
    if str(mod['value']).startswith('['):
      mod['value'] = str(group[1])+str(mod['value'])
      if group[3] == True:
        group[2] = ''
        modDescr = group[1]
    if str(mod['soulburn']).startswith('['):
      mod['soulburn'] = str(group[1])+str(mod['soulburn'])
    group[0].append({'value':mod['value'], 'soulburn':mod['soulburn'],
                     'multiplier':group[2], 'description':modDescr})
  constGroup.append({'value':1.871, 'soulburn':1.871,
                     'multiplier':'', 'description':'constant'})
  descr  = ""
  value  = ""
  simp   = ""
  sb     = ""
  simpSb = ""

  simpValCalc = 1
  simpSbCalc = 1
  if len(constGroup):
    for item in constGroup:
      simpValCalc = calcMod(simpValCalc, item['value'], 6)
      simpSbCalc = calcMod(simpSbCalc, item['value'], 6)
    
  if len(addGroup):
    s = '('
    descr +=s; value +=s; simp +=s; sb +=s; simpSb +=s
    descr,value,simp,sb,simpSb = constructModString( \
                              info, [descr,value,simp,sb,simpSb], \
                              addGroup, ' + ', 4, simpValCalc, simpSbCalc)
    descr += ')'; value += ')'; simp += ')'; sb += ')'; simpSb += ')'

  if len(multiGroup):
    s = '(1 + ('
    if descr != "":
      s = ' * '+s
    descr +=s; value +=s; simp +=s; sb +=s; simpSb +=s
    descr,value,simp,sb,simpSb = constructModString( \
                              info, [descr,value,simp,sb,simpSb], \
                              multiGroup, ' + ', 6, 1, 1)
    descr += '))'; value += '))'; simp += '))'; sb += '))'; simpSb += '))'

  if len(constGroup) and descr != "":
    s = ' * '
    sep = ' * '
    descr +=s; value +=s; sb +=s;
    count = 0
    for item in constGroup:
      if count is not 0:
        descr += sep; value += sep; sb += sep;
      #if str(val).startswith('[') is True:
      descr+=item['description']
      value+=str(item['value'])
      if str(item['value']).startswith('[') is True:
        simp+=str(item['description'])+str(item['value'])
      sb+=str(item['soulburn'])
      if str(item['value']).startswith('[') is True:
        simpSb+=str(item['value'])
      count+=1
    
  #print('descr : '+descr)
  #print('value : '+value)
  #print('simp  : '+simp)
  #print('sb    : '+sb)
  #print('simpSb: '+simpSb)

  if 'simpleDmgMod' in skillJson:
    if skillJson['simpleDmgMod']['description'] != descr or \
       skillJson['simpleDmgMod']['value'] != value or \
       skillJson['simpleDmgMod']['simplified'] != simp or \
       skillJson['simpleDmgMod']['soulburn'] != sb or \
       skillJson['simpleDmgMod']['simplifiedSoulburn'] != simpSb:
      print('Changes in '+fileName)

  skillJson['simpleDmgMod'] = OrderedDict()
  skillJson['simpleDmgMod']['description'] = descr
  skillJson['simpleDmgMod']['value'] = value
  skillJson['simpleDmgMod']['simplified'] = simp
  skillJson['simpleDmgMod']['soulburn'] = sb
  skillJson['simpleDmgMod']['simplifiedSoulburn'] = simpSb

</code></pre>












<pre><code>
#### Read damage modifiers from old format and put in new format
./jsonAct2.py custom all damageModifiers "path=['list:skills', '*']"


def custom(dictVar):
  skillJson = dictVar['jsonData']
  stats = {}
  for mod in skillJson["damageModifiers"]:
    if mod['name'] == "pow":
      stats['pow'] = mod['value'],mod['soulburn']
    elif mod['name'] == "statModifier":
      stats[mod['stat']] =  mod['value'],mod['soulburn']
  print('stats = '+str(stats))
  print('--------------------------------------------------------------')
  
  if 'pow' not in stats:
      stats['pow'] = 0,0
  descr  = ""
  value  = ""
  simp   = ""
  sb     = ""
  simpSb = ""
  if stats['pow'][0] != 0:
    if 'atk' in stats:
      if descr != "":
        descr = descr+' + '
      descr = descr+'(atk_rate * hero_atk)'
      if value != "":
        value = value+' + '
      value = value+'('+str(stats['atk'][0])+' * hero_atk)'
      if simp != "":
        simp = simp+' + '
      simp = simp+'('+str(round(stats['atk'][0] * stats['pow'][0] * 1.871,4))+' * hero_atk)'
      if sb != "":
        sb    = sb+' + '
      sb    = sb+'('+str(stats['atk'][1])+' * hero_atk)'
      if simpSb != "":
        simpSb = simpSb+' + '
      simpSb = simpSb+'('+str(round(stats['atk'][1] * stats['pow'][1] * 1.871,4))+' * hero_atk)'
    if 'def' in stats:
      if descr != "":
        descr = descr+' + '
      descr = descr+'(def_rate * hero_def)'
      if value != "":
        value = value+' + '
      value = value+'('+str(stats['def'][0])+' * hero_def)'
      if simp != "":
        simp = simp+' + '
      simp = simp+'('+str(round(stats['def'][0] * stats['pow'][0] * 1.871,4))+' * hero_def)'
      if sb != "":
        sb    = sb+' + '
      sb    = sb+'('+str(stats['def'][1])+' * hero_def)'
      if simpSb != "":
        simpSb = simpSb+' + '
      simpSb = simpSb+'('+str(round(stats['def'][1] * stats['pow'][1] * 1.871,4))+' * hero_def)'
    if 'hp' in stats:
      if descr != "":
        descr = descr+' + '
      descr = descr+'(hp_rate * hero_hp)'
      if value != "":
        value = value+' + '
      value = value+'('+str(stats['hp'][0])+' * hero_hp)'
      if simp != "":
        simp = simp+' + '
      simp = simp+'('+str(round(stats['hp'][0] * stats['pow'][0] * 1.871,4))+' * hero_hp)'
      if sb != "":
        sb    = sb+' + '
      sb    = sb+'('+str(stats['hp'][0])+' * hero_hp)'
      if simpSb != "":
        simpSb = simpSb+' + '
      simpSb = simpSb+'('+str(round(stats['hp'][1] * stats['pow'][1] * 1.871,4))+' * hero_hp)'

    if descr != "":
      descr = '('+descr+')'
    if value != "":
      value = '('+value+')'
    if simp != "":
      simp = '('+simp+')'
    if sb != "":
      sb = '('+sb+')'
    if simpSb != "":
      simpSb = '('+simpSb+')'
      
    if 'spd' in stats:
      if descr != "":
        descr = descr+' * '
      descr = descr+'(1 + (spd_rate * hero_spd))'
      if value != "":
        value = value+' * '
      value = value+'(1 + ('+str(stats['spd'][0])+' * hero_spd))'
      if simp != "":
        simp = simp+' * '
      simp = simp+'(1 + ('+str(round(stats['spd'][0],6))+' * hero_spd))'
      if sb != "":
        sb    = sb+' * '
      sb    = sb+'(1 + ('+str(stats['spd'][0])+' * hero_spd))'
      if simpSb != "":
        simpSb = simpSb+' * '
      simpSb = simpSb+'(1 + ('+str(round(stats['spd'][1],6))+' * hero_spd))'
    
    descr = descr+' * pow! * constant'
    if value != "":
      value = value+' * '+str(stats['pow'][0])+' * 1.871'
    if sb != "":
      sb    = sb+' * '+str(stats['pow'][1])+' * 1.871'
  print('descr = '+descr)
  print('value = '+value)
  print('simp  = '+simp)
  print('sb    = '+sb)
  print('simpSb= '+simpSb)
  print('')
  #return
  skillJson['simpleDmgMod'] = OrderedDict()
  skillJson['simpleDmgMod']['description'] = descr
  skillJson['simpleDmgMod']['value'] = value
  skillJson['simpleDmgMod']['simplified'] = simp
  skillJson['simpleDmgMod']['soulburn'] = sb
  skillJson['simpleDmgMod']['simplifiedSoulburn'] = simpSb

</code></pre>