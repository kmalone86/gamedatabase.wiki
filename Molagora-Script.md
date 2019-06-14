Test code, working on way to modify all molagora for next patch.

<pre><code>
#!/usr/bin/python3

import sys
import json
import collections
from collections import OrderedDict
import os.path
import ast
import itertools


fileName='all'



molagora = OrderedDict()
molagora['3'] = {}
molagora['4'] = {}
molagora['5'] = {}
'''
# Example heroes
#molagora['3']['1'] = None..
#molagora['3']['2'] = Bask(S3), Carrot(S2)
#molagora['3']['3'] = Alexa(S1)
#molagora['3']['4'] = Aither(S1/S2)
#molagora['3']['5'] = Montmorancy
#molagora['3']['6'] = Alexa(S2/S3)
#molagora['3']['7'] = Aither(S3)
#molagora['4']['1'] = Khawazu(S2)
#molagora['4']['2'] = Armin(S3)
#molagora['4']['3'] = ML-Lots(S2)
#molagora['4']['4'] = Crozet(S1/S2)
#molagora['4']['5'] = Cidd
#molagora['4']['6'] = Armin(S2)
#molagora['4']['7'] = Khawazu(S1/S3)
#molagora['5']['1'] = Cermia(S2), Tamarinne(S3)
#molagora['5']['2'] = Diene(S3)
#molagora['5']['3'] = Destina(S2)
#molagora['5']['4'] = Aramintha(S1/S2), ML-Kise(S1/S2)
#molagora['5']['5'] = Cecilia, Luna
#molagora['5']['6'] = Destina(S1)
#molagora['5']['7'] = Cermia(S1/S3), Tamarinne(S1/S2)

#       star  lvls
molagora['3']['1'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['3']['2'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['3']['3'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['3']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['3']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['3']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['3']['7'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]


molagora['4']['1'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['4']['2'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['4']['3'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['4']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['4']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['4']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['4']['7'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]


molagora['5']['1'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['5']['2'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['5']['3'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['5']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['5']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['5']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['5']['7'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0},
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
'''

#       star  lvls
molagora['3']['1'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold': 0}
]
molagora['3']['2'] = [
  {'rare': 2, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 18000},
  {'rare': 3, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 35000}
]
molagora['3']['3'] = [
  {'rare': 2, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 14000},
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000}
]
molagora['3']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 2, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 22000},
  {'rare': 3, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 35000},
  {'rare': 4, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 40000}
]
molagora['3']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 4, 'epic': 0, 'mola': 6, 'mGo': 0, 'gold': 44000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000}
]
molagora['3']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 1, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 17000},
  {'rare': 2, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 30000},
  {'rare': 4, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 40000},
  {'rare': 6, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['3']['7'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 0, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 12000},
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 4, 'epic': 0, 'mola': 4, 'mGo': 0, 'gold': 36000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000},
  {'rare': 6, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['4']['1'] = [
  {'rare': 8, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 60000}
]
molagora['4']['2'] = [
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 0, 'epic': 1, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['4']['3'] = [
  {'rare': 1, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 9000},
  {'rare': 3, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 35000},
  {'rare': 0, 'epic': 1, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['4']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 1, 'epic': 0, 'mola': 4, 'mGo': 0, 'gold': 21000},
  {'rare': 1, 'epic': 0, 'mola': 7, 'mGo': 0, 'gold': 33000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 1, 'gold': 80000}
]
molagora['4']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 1, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 17000},
  {'rare': 3, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 35000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 2, 'gold': 100000}
]
molagora['4']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 1, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 17000},
  {'rare': 2, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 30000},
  {'rare': 4, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 40000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 2, 'gold': 100000}
]
molagora['4']['7'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 0, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 12000},
  {'rare': 1, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 17000},
  {'rare': 2, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 30000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 2, 'gold': 100000}
]
molagora['5']['1'] = [
  {'rare': 0, 'epic': 8, 'mola': 0, 'mGo': 2, 'gold': 80000}
]
molagora['5']['2'] = [
  {'rare': 5, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 37000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 2, 'gold': 100000}
]
molagora['5']['3'] = [
  {'rare': 3, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 19000},
  {'rare': 5, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 45000},
  {'rare': 0, 'epic': 3, 'mola': 0, 'mGo': 2, 'gold': 130000}
]
molagora['5']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 3, 'epic': 0, 'mola': 4, 'mGo': 0, 'gold': 31000},
  {'rare': 5, 'epic': 0, 'mola': 7, 'mGo': 0, 'gold': 53000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 2, 'gold': 100000}
]
molagora['5']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 5, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 37000},
  {'rare': 7, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 55000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 3, 'gold': 120000}
]
molagora['5']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 2, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 22000},
  {'rare': 4, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 40000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 3, 'gold': 120000}
]
molagora['5']['7'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 0, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 12000},
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 4, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 40000},
  {'rare': 7, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 55000},
  {'rare': 0, 'epic': 3, 'mola': 0, 'mGo': 3, 'gold': 150000}
]


#       star  lvls  (AFTER 3/27/2019 patch)
molagora['3']['1'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold': 0}
]
molagora['3']['2'] = [
  {'rare': 2, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 14000},
  {'rare': 3, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 35000}
]
molagora['3']['3'] = [
  {'rare': 2, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 14000},
  {'rare': 3, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 23000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000}
]
molagora['3']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 2, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 18000},
  {'rare': 3, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 23000},
  {'rare': 4, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 40000}
]
molagora['3']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 3, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 23000},
  {'rare': 4, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 32000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000}
]
molagora['3']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 1, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 13000},
  {'rare': 2, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 18000},
  {'rare': 4, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 32000},
  {'rare': 6, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['3']['7'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 3, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 23000},
  {'rare': 4, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 28000},
  {'rare': 5, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 37000},
  {'rare': 6, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['4']['1'] = [
  {'rare': 8, 'epic': 0, 'mola': 5, 'mGo': 0, 'gold': 60000}
]
molagora['4']['2'] = [
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 0, 'epic': 1, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['4']['3'] = [
  {'rare': 1, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 9000},
  {'rare': 3, 'epic': 0, 'mola': 4, 'mGo': 0, 'gold': 31000},
  {'rare': 0, 'epic': 1, 'mola': 0, 'mGo': 1, 'gold': 50000}
]
molagora['4']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 1, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 13000},
  {'rare': 1, 'epic': 0, 'mola': 4, 'mGo': 0, 'gold': 21000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 1, 'gold': 80000}
]
molagora['4']['5'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 1, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 17000},
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 1, 'gold': 80000}
]
molagora['4']['6'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 1, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 13000},
  {'rare': 2, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 22000},
  {'rare': 4, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 32000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 1, 'gold': 80000}
]
molagora['4']['7'] = [##
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 1, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 13000},
  {'rare': 2, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 22000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 1, 'gold': 80000}
]
molagora['5']['1'] = [##
  {'rare': 8, 'epic': 0, 'mola': 0, 'mGo': 2, 'gold': 80000}
]
molagora['5']['2'] = [##
  {'rare': 5, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 33000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 2, 'gold': 100000}
]
molagora['5']['3'] = [##
  {'rare': 3, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 19000},
  {'rare': 5, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 37000},
  {'rare': 0, 'epic': 3, 'mola': 0, 'mGo': 2, 'gold': 130000}
]
molagora['5']['4'] = [
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 5, 'epic': 0, 'mola': 6, 'mGo': 0, 'gold': 49000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 1, 'gold': 80000}
]
molagora['5']['5'] = [##
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 5, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 33000},
  {'rare': 7, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 47000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 2, 'gold': 100000}
]
molagora['5']['6'] = [##
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 2, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 22000},
  {'rare': 4, 'epic': 0, 'mola': 4, 'mGo': 0, 'gold': 36000},
  {'rare': 5, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 45000},
  {'rare': 0, 'epic': 2, 'mola': 0, 'mGo': 1, 'gold': 80000}
]
molagora['5']['7'] = [##
  {'rare': 0, 'epic': 0, 'mola': 1, 'mGo': 0, 'gold': 4000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 0, 'epic': 0, 'mola': 2, 'mGo': 0, 'gold': 8000},
  {'rare': 3, 'epic': 0, 'mola': 3, 'mGo': 0, 'gold': 27000},
  {'rare': 4, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 40000},
  {'rare': 7, 'epic': 0, 'mola': 0, 'mGo': 1, 'gold': 55000},
  {'rare': 0, 'epic': 3, 'mola': 0, 'mGo': 1, 'gold': 110000}
]

catalyst = OrderedDict()
catalyst['aries'] = {'rare':'path-power-loop', 'epic':'nightmare-mask'}
catalyst['taurus'] = {'rare':'shiny-enchantment', 'epic':'horn-of-desire'}
catalyst['gemini'] = {'rare':'ring-of-glory', 'epic':'fused-nerve'}
catalyst['cancer'] = {'rare':'baby-mouse-insignia', 'epic':'the-heart-of-hypocrisy'}
catalyst['leo'] = {'rare':'twisted-fang', 'epic':'blazing-soul'}
catalyst['virgo'] = {'rare':'flame-of-soul', 'epic':'demon-blood-gem'}
catalyst['libra'] = {'rare':'mysterious-flash', 'epic':'reingar-student-id'}
catalyst['scorpio'] = {'rare':'sharp-spearhead', 'epic':'black-curse-powder'}
catalyst['sagittarius'] = {'rare':'archers-vision', 'epic':'mercenarys-medicine'}
catalyst['capricorn'] = {'rare':'slime-jelly', 'epic':'dragons-wrath'}
catalyst['aquarius'] = {'rare':'leather-sheath', 'epic':'fighter-medal'}
catalyst['pisces'] = {'rare':'strange-jelly', 'epic':'ancient-creature-nucleus'}

'''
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
  print('insert    "fileName" "prevVariable" "insertVariable" "value"')
  print('replace   "fileName" "prevVariable" "newVariable"')
  print('delete    "fileName" "deleteVariable"')
  print('set       "fileName" "variable" "value"')
  print('copy      "fileName" "fromVariable" "toVariable"')
  print('move      "fileName" "variable" "indexNumber"')
  print('addToDict "fileName" "variable" "newVariable" "value"')
  print('addToList "fileName" "variable" "value"')
  print('print     "fileName" "variable"')
  print('fromFile  "fileName1" "fullPath" "fileName2" "fullPath"')
  print('genPath   (list of variable types and values)......')
  print('          dict "dictName"              -Named dict for path')
  print('          list "listName"              -Named list for path')
  print('          item "index"                 -Unnamed item in dict or list')
  print('          value "valueName"            -Value for path')
  print('          var  "varType" "path..." varEnd')
  print('               (special var keywords)')
  print('               fileNameNoEx - replaced by filename without extension')
  print('                                       -If variable is defined by')
  print('                                        by another variable')
  print('')
  print('"fileName":all = preform action on all .json')
  print('"value" Value is taken liternally, use \\" for strings.')
  print('')
  print('Optional:')
  print('path=[]   Will scope search to only path.')
  print('          * = wild card, so [\'*\'] for all or [\'item\':1, \'*\']')
  print('              [\'item\':1, \'*\']   [\'dict\':*, \'*\']')
  print('              Recommend using -printPath to see value.')
  print('filename     Overwrite filename at end of line.')
  print('findVal      When searching for var, ensure this is value.')
  print('')
  quit()
if len(sys.argv) < 2:
  displayHelp()

fileName = ''
fromFileName = ''
prevVar = ''
newVar = ''
value = ''
searchVar = ''
findVal = ''

writeOutput = True
printOutput = False
printPath = False
skipArgs = False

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
    if len(sys.argv) < cmdIndex+1+4:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    newVar = sys.argv[cmdIndex+3]
    value = sys.argv[cmdIndex+4]
    searchVar = prevVar
    cmdIndex += 5
elif command == 'replace':
    if len(sys.argv) < cmdIndex+1+3:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    newVar = sys.argv[cmdIndex+3]
    searchVar = prevVar
    cmdIndex += 3
elif command == 'delete':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    searchVar = newVar
    cmdIndex += 2
elif command == 'set':
    if len(sys.argv) < cmdIndex+1+3:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    value = sys.argv[cmdIndex+3]
    searchVar = newVar
    cmdIndex += 4
elif command == 'copy':
    if len(sys.argv) < cmdIndex+1+3:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    newVar = sys.argv[cmdIndex+3]
    searchVar = prevVar
    cmdIndex += 4
elif command == 'move':
    if len(sys.argv) < cmdIndex+1+3:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    value = int(sys.argv[cmdIndex+3])
    searchVar = newVar
    cmdIndex += 4
elif command == 'addToDict':
    if len(sys.argv) < cmdIndex+1+4:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    newVar = sys.argv[cmdIndex+3]
    value = sys.argv[cmdIndex+4]
    searchVar = prevVar
    cmdIndex += 5
elif command == 'addToList':
    if len(sys.argv) < cmdIndex+1+3:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    value = sys.argv[cmdIndex+3]
    searchVar = prevVar
    cmdIndex += 4
elif command == 'genPath':
    skipArgs = True
elif command == 'print':
    if len(sys.argv) < cmdIndex+1+2:
        displayHelp()
    fileName = sys.argv[cmdIndex+1]
    newVar = sys.argv[cmdIndex+2]
    searchVar = newVar
    writeOutput = False
    cmdIndex += 2
elif command == 'fromFile':
    if len(sys.argv) < cmdIndex+1+4:
        displayHelp()
    fromFileName = sys.argv[cmdIndex+1]
    prevVar = sys.argv[cmdIndex+2]
    fileName = sys.argv[cmdIndex+3]
    newVar = sys.argv[cmdIndex+4]
    cmdIndex += 4
elif command == 'test':
    print('Test Run:')
else:
  displayHelp()

path = None

if skipArgs == False:
    while(cmdIndex < len(sys.argv)):
      if sys.argv[cmdIndex].startswith('path='):
          path = ast.literal_eval(sys.argv[cmdIndex][5:])
          print('path set to '+str(path))
      elif sys.argv[cmdIndex] == 'filename':
          fileName = sys.argv[cmdIndex+1]
          print('fileName changed to '+fileName)
          cmdIndex += 1
      elif sys.argv[cmdIndex] == 'findVal':
          findVal = sys.argv[cmdIndex+1]
          print('find Value must equal '+findVal)
          cmdIndex += 1
      else:
          break
      cmdIndex += 1
'''
def generatePath(items, recursiveStep):
    index = 0
    path = []
    while(index < len(items)):
        if items[index] == 'dict':
            if len(items) < index+1+1:
                print('Dict requires a name')
                quit()
            index += 1
            hop = 'dict:'+items[index]
            path.append(hop)
        elif items[index] == 'list':
            if len(items) < index+1+1:
                print('list requires a name')
                quit()
            index += 1
            hop = 'list:'+items[index]
            path.append(hop)
        elif items[index] == 'item':
            if len(items) < index+1+1:
                print('item requires a number')
                quit()
            index += 1
            try:
              int(items[index])
            except ValueError:
                print('item requires a number')
                quit()
            hop = 'list:'+items[index]
            path.append(hop)
        elif items[index] == 'var':
            if len(items) < index+1+3:
                print('var requires a type, path, and varEnd')
                quit()
            if recursiveStep != 0:
                print('Currently do not support var within var')
                quit()
            index += 1
            hop = '\'var:{\\\'type\\\':\\\''+items[index]+'\\\', \\\'value\\\':'
            index += 1
            ret,retIndex = generatePath(items[index:], recursiveStep+1)
            ret = str(ret).replace("'","\\'")
            hop = hop+str(ret)+'}\''
            path.append(str(hop))
            #print(path)
            index += retIndex
        elif items[index] == 'varEnd':
            if recursiveStep == 0:
                print('varEnd requires a var first')
                quit()
            index += 1
            break
        elif items[index] == 'value':
            if len(items) < index+1+1:
                print('value requires a value')
                quit()
            index += 1
            hop = items[index]
            path.append(hop)
        else:
            print('Expected type, got \''+str(items[index])+'\'')
            quit()
        index += 1
    return path, index
'''
if command == 'genPath':
    path,index = generatePath(sys.argv[2:], 0)
    #print(path)
    print('"'+str(path).replace("\"","")+'"')
    quit()
'''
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

# Returns exact path of variable
def findVar(jsonData, fullPath):
    ret = None
    for hop in fullPath:
        pathTypeA,pathValueA = convertPath(hop)
        if pathValueA not in jsonData:
            return None
        ret = [jsonData, pathValueA]
        jsonData = jsonData[pathValueA]
    return ret

# Returns exact value of variable
def findVarValue(jsonData, fullPath):
    ret = None
    for hop in fullPath:
        pathTypeA,pathValueA = convertPath(hop)
        if pathValueA not in jsonData:
            return None
        jsonData = jsonData[pathValueA]
    return jsonData

# Reads fullPath and replaces var:.... with real value
def replacePathVariables(jsonFileName, jsonData, fullPath):
    newPath = []
    for hop in fullPath:
        if hop.startswith('var:'):
            varHop = ast.literal_eval(hop[4:])
            if varHop['value'] == 'fileNameNoEx':
                foundVal = os.path.splitext(jsonFileName)[0]
            else:
                foundVal = findVarValue(jsonData, varHop['value'])
            hop = varHop['type']+':'+foundVal
        newPath.append(hop)
    return newPath

#print(ast.literal_eval(sys.argv[cmdIndex+1]))
#with open('luna.json', 'r') as infile:
#  inJson = json.load(infile, object_pairs_hook=OrderedDict)
#  fixedFath =replacePathVariables(inJson, ast.literal_eval(sys.argv[cmdIndex+1]))
#  print(fixedFath)
  #print(findVarValue(inJson, ast.literal_eval(sys.argv[cmdIndex+1])))
#quit()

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

# Create decoder, so we can decode strings to OrderedDict.
decoder = json.JSONDecoder(object_pairs_hook=collections.OrderedDict)



findChanges = False
printMolagora = False
updateMolagora = True

# Main
for fileName in fileList:
    with open(fileName, 'r') as infile:
        inJson = json.load(infile, object_pairs_hook=OrderedDict)
        name = findDictWithVar(inJson, 'name', [])
        name = name[0]['jsonData']['name']
        rarity = findDictWithVar(inJson, 'rarity', [])
        rarity = str(rarity[0]['jsonData']['rarity'])
        zodiac = findDictWithVar(inJson, 'zodiac', [])
        zodiac = str(zodiac[0]['jsonData']['zodiac'])
        enhancements = findDictWithVar(inJson, 'enhancement', [])
        display = ''
        display =  "".join((
          display,
          fileName+' '+name+' '+rarity+' '+zodiac+' skillLvls:'))

        for skillEnh in enhancements:
          if 'list:skills' not in skillEnh['path']:
            continue
          display =  "".join((
            display,
            ' '+str(len(skillEnh['jsonData']['enhancement']))))
        #print(display)

        if zodiac not in catalyst:
          print('Error: Bad zodiac.  '+display)
        
        if rarity not in molagora:
          print('Error: Bad molagora hero rarity.  '+display)
          continue
        molaValues = molagora[rarity]
        
        for skillEnh in enhancements:
          if 'list:skills' not in skillEnh['path']:
            continue
          numItems = str(len(skillEnh['jsonData']['enhancement']))
          if numItems not in molaValues:
            print('Error: Bad molagora max level.  '+display)
            continue
          lvl = -1
          for enhLevel in skillEnh['jsonData']['enhancement']:
            lvl = lvl + 1
            resourceList = enhLevel['resources']
            # Construct expected.
            expectedList = []
            tmpList = []
            for item in molaValues[numItems][lvl]:
              if molaValues[numItems][lvl][item] != 0:
                itemName = item
                if itemName == 'mola':
                  itemName = 'molagora'
                elif itemName == 'mGo':
                  itemName = 'molagorago'
                elif itemName == 'rare':
                  itemName = catalyst[zodiac]['rare']
                elif itemName == 'epic':
                  itemName = catalyst[zodiac]['epic']
                #lvlList = OrderedDict([('item', itemName)])
                #lvlList.append(('item', itemName))
                tmpList.append(('item', itemName))
                tmpList.append(('qty', molaValues[numItems][lvl][item]))
                expectedList.append(OrderedDict(tmpList))
            if updateMolagora:
              enhLevel['resources'] = expectedList

            # Read current values
            if findChanges:
              for item in resourceList:
                itemName = item['item']
                itemQty = item['qty']
                if itemName == 'molagora':
                  itemName = 'mola'
                elif itemName == 'molagorago':
                  itemName = 'mGo'
                elif itemName == 'gold':
                  itemName = 'gold'
                elif itemName == catalyst[zodiac]['rare']:
                  itemName = 'rare'
                elif itemName == catalyst[zodiac]['epic']:
                  itemName = 'epic'
                else:
                  continue
                if molaValues[numItems][lvl][itemName] != itemQty:
                  print('Changing ('+numItems+','+str(lvl)+','+itemName+') '+str(molaValues[numItems][lvl][itemName])+' '+str(itemQty))
                  molaValues[numItems][lvl][itemName] = itemQty
        if updateMolagora:
          writeJson(fileName, inJson)

if printMolagora:
  for molaStar in molagora:
    for molaMax in molagora[molaStar]:
      print('molagora[\''+molaStar+'\'][\''+molaMax+'\'] = [')
      for molaLvl in molagora[molaStar][molaMax]:
        if(molaLvl == molagora[molaStar][molaMax][-1]):
          print('  '+str(molaLvl))
        else:
          print('  '+str(molaLvl)+',')
      print(']')
          #print('  '+molagora[molaStar][molaMax][molaLvl])
    
'''

   molagora = OrderedDict()
molagora['3'] = {}
molagora['4'] = {}
molagora['5'] = {}
#       star  lvls
molagora['3']['1'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0, 'gold':0}
]
molagora['3']['2'] = [
  {'rare': 0, 'epic': 0, 'mola': 0, 'mGo': 0     if command == 'fromFile':
            with open(fromFileName, 'r') as fromfile: 
                fromJson = json.load(fromfile, object_pairs_hook=OrderedDict)
                tmpPrevVar = replacePathVariables(fileName,inJson,ast.literal_eval(prevVar))
                tmpNewVar = replacePathVariables(fromFileName,fromJson,ast.literal_eval(newVar))
                tmpPrevVar = findVarValue(fromJson, tmpPrevVar)
                if tmpPrevVar is None:
                    print(fileName+' failed to find values in '+fromFileName)
                    continue
                jsonPtr,tmpNewVar = findVar(inJson, tmpNewVar)
                jsonPtr[tmpNewVar] = tmpPrevVar
                if writeOutput:
                    writeJson(fileName, inJson)
                if printOutput:
                    printJson(inJson)
            continue

        dictList = findDictWithVar(inJson, searchVar, [])
        if len(dictList) <= 0:
            print(searchVar+' was not found in '+fileName+'.')
        for dictVar in dictList:
            print('looking at path '+str(dictVar['path']))
            if findVal and dictVar['jsonData'][searchVar] != ast.literal_eval(findVal):
                print('skipping path '+str(dictVar['path']))
                continue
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
            print('good path')
            if printPath:
                print('Path: '+str(dictVar['path']))
            if command == 'insert':
                insertDictVar(dictVar['jsonData'], prevVar, newVar)
                dictVar['jsonData'][newVar] = ast.literal_eval(value)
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
            elif command == 'addToDict':
                dictVar['jsonData'][prevVar][newVar] = ast.literal_eval(value)
            elif command == 'addToList':
                if isinstance(ast.literal_eval(value), collections.Mapping):
                    dictVar['jsonData'][prevVar].append(decoder.decode(value))
                else:
                    dictVar['jsonData'][prevVar].append(ast.literal_eval(value))
            elif command == 'print':
                print(dictVar['jsonData'][newVar])
            else:
                continue
        if writeOutput:
            writeJson(fileName, inJson)
        if printOutput:
            printJson(inJson)
'''
</code></pre>