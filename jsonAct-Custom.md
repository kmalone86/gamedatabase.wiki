#### Read damage modifiers from old format and put in new format
<pre><code>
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