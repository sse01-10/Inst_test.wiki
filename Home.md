Welcome to the Inst_test wiki!

main<br>
　InstrumentWorker<br>

sub<br>
　calc<br>
　home<br>
　instrument<br>

Welcome to the Inst_test wiki!

main<br>
　InstrumentWorker<br>

sub<br>
　calc<br>
　home<br>
　instrument<br>


import os
import sys
import random
import time
import numpy as np

START_EXE = 'EXE START'
R_UPDATED = 'UPDATED'
W_REQUEST_UPDATE = 'REQUEST UPDATE'
W_UPDATE_COMPLETE = 'UPDATE_COMPLETE'

W_TEST_PROCESS = 'TEST PROCESS'
R_TEST_COMPLETE = 'TEST COMPLETE'
W_REQUEST_FIELD = 'REQUEST FIELD'
R_RECIEVE_FIELD = 'RECEIVE FIELD'

R_TRAIN_COMPLETE = 'TRAIN COMPLETE'
W_TRAIN_START = 'TRAIN START'
W_PROGRAM_TERM = 'FINISH'
R_OK = 'OK'

npx = np.loadtxt('Resources\inputfile.csv',delimiter=",")

print(npx)
print(npx.shape)

npx_reshape = npx.reshape(-1,15*8*12)

print(npx_reshape)
print(npx_reshape.shape)

SCALE_STEP = 0.05
SCALE_RANGE_MIN = 0.0
SCALE_RANGE_MAX = 1.0
SCALE_DIM = 2


def Scalling_old(target):
    scalData = []
    i = 0.0
    index = 0

    for i in target:

        print("current=")
        print(i)

        for currentStep in range(0,10): #range(SCALE_RANGE_MIN,SCALE_RANGE_MAX-SCALE_STEP,SCALE_STEP):
      
            if round(currentStep * 0.1,5) <= i and i <= round(currentStep * 0.1 + SCALE_STEP,5):
                #10単位でデータ変更            
                scalData.append(round(currentStep*0.1,5))
                break
                
                #end main for
        print("scale=")
        print(scalData[index])
        index += 1

    print(scalData)
    return scalData

def Scalling_fix(target,num):
    scalData = []
    i = 0.0
    index = 0

    for i in target:

        print("current=")
        print(i)
        scalData.append(round(i,num))

        print("scale=")
        print(scalData[index])
        index += 1

    print(scalData)
    return scalData

def Scalling_frex(target,step,num):
    scalData = []
    i = 0.0
    currentStep = 0.00
    index = 0

    #場合によってはflattenする

    for i in target:
        currentStep = 0.00
        print("current=")
        print(i)

        while True:
            if i <= round(currentStep,num+2):
                scalData.append(round(currentStep, num))
                break

            currentStep += step
        
        print("scale=")
        print(scalData[index])
        index += 1
        
    return scalData


def get_input():
    inputStr = input()
    mList = inputStr.split(',')
    return mList

episodes = 500

times = 50

print(START_EXE,flush=True)

#未処理
#shuffle
#peak select
#→arrayの場合 =  np.amax(要素) or np.amax(要素,axis=0)
#→ndarrayの場合 = np.max(要素)

while True:

    inputList = get_input()

    if inputList[0] == W_REQUEST_UPDATE:
        data = R_UPDATED
        data += ','
        data += str(random.randint(0,7))
        data += ','
        data += str(random.randint(0,14))
        data += ','
        data += "n"

        print(data,flush=True)

    if inputList[0] == W_TRAIN_START:
        print(R_TRAIN_COMPLETE,flush=True)


    if inputList[0] == W_REQUEST_FIELD:
        npx_selected = npx_reshape[random.randint(0,9)]
        npx_nm = Scalling_frex(npx_selected,SCALE_STEP,SCALE_DIM)
        retData = R_RECIEVE_FIELD
        retData += ','

        for i in npx_nm:
            retData += str(i)
            retData += ','

        print(retData,flush=True)

    if inputList[0] == W_TEST_PROCESS:
        print(R_TEST_COMPLETE,flush=True)

    if inputList[0] == W_PROGRAM_TERM:
        print(R_OK,flush=True)
        break