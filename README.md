# KLA---2026
import json
import math

def addy(a, area, ycenter):
    coveragey, starty = area[1], area[1]
    endy = area[1] + area[3]
    xcenter = area[0]
    centers = []
    while(coveragey < endy):
        coveragey += a
        ycenter += ((math.sqrt(3) * a) / 2)
        centers.append([xcenter, ycenter])
    return centers, coveragey

def find_centers(a, area, index):
    startx = area[0]
    starty = area[1]
    endx = startx + area[2]
    endy = starty + area[3]

    xcenter, ycenter = 0, 0

    coveragex = startx
    coveragey = starty

    i = index
    centers = []

    while(coveragex < endx):
        if(i % 2 == 0):
            xcenter = (a / 2) + coveragex
            coveragex += a
            ycenter = starty
            while(coveragey < endy):
                coveragey += math.sqrt(3) * a
                ycenter += (math.sqrt(3) * a)
                centers.append([xcenter, ycenter])
            coveragey = starty

        else:
            xcenter += ((math.sqrt(3) * a) / 2)
            coveragex += math.sqrt(3) * a
            ycenter = starty
            centers.append([xcenter, ycenter])
            while(coveragey < endy):
                if(coveragey == starty):
                    coveragey += ((math.sqrt(3) * a))
                else:
                    coveragey += (math.sqrt(3) * a)
                ycenter += ((math.sqrt(3) * a))
                centers.append([xcenter, ycenter])            
            coveragey = starty
        i += 1
    return centers, coveragex, coveragey, i






with open("Milestone1_input.json",'r') as filei:
    data = json.load(filei)
#print(data)

result = []

for i in data:
    test_case = i
    care_areas = test_case["care_areas"]
    side = test_case["side"]
    #print(care_areas)
    case = []
    care_areas.sort(key = lambda x: x[0])
    n = len(care_areas)
    care_areas_new = []
    care_areas_new.append(care_areas[0])

    #print(care_areas_new[0])
    for j in range(1, n):
        if(int(care_areas_new[-1][0]) == int(care_areas[j][0])):
            care_areas_new[-1][1] = max(care_areas_new[-1][1], care_areas[j][1])
            care_areas_new[-1][0] = min(care_areas_new[-1][0], care_areas[j][0])
            care_areas_new.append(care_areas_new[-1])
        else:
            care_areas_new.append(care_areas[j])
        #print(care_areas_new[-1])
    previousx, previousy = 0, 0
    for j in care_areas_new:
        if(j[0] < previousx):
            if(j[1] + j[3] > previousy):
                end = previousx
                li = [j[0], previousy, previousx - j[0], j[1] + j[3] - previousy]
                ycenter = case[-1][1]
                it, previousy = addy(side, li, ycenter)
                j[2] = j[2] - (j[0] - end)
                j[0] = end
                r1, previousx, previousy, index = find_centers(side, j, index)
                r1.extend(it)
                if(r1 not in case):
                    case.extend(r1)
            else:
                end = previousx
                j[2] = j[2] - (previousx - j[0])
                j[0] = end
                r1, previousx, previousy, index = find_centers(side, j, index)
                if(r1 not in case):
                    case.extend(r1)
        else:
            r, previousx, previousy, index = find_centers(side, j, 0)
            case.extend(r)
        '''print(j, side)
        print()
        print(case)'''

    result.append(case)
    case = []
with open("output.json", 'w') as fileo:
    json.dump(result, fileo, indent = 4)
fileo.close()
