#!/usr/bin/env python
# -*- coding: utf-8 -*-

#env start

from PIL import Image
import os
import sys
import random
import numpy as np
import matplotlib.pyplot as plt

class bias(object):
    def make(self, tData, vData, env_name=""):
        self.env_name = env_name
        self.width = 15
        self.height = 8
        self.channel = 1
        self.additionalChannel = 1
        self.index_teacher = 0
        self.field_all = []
        self.field = []
        self.test_fields = []
        self.renderData = []
        self.reward = 0
        self.done = False
        self.action_space = 5

        self.currentState = []
        self.threshold = 0.995
        self.currentMax = 0
        self.currentTarget = []
        self.oldState = []
        self.is_overRange = False
        
        self.reward_not_target = -1
        self.reward_out_range = -1
        self.reward_continue = 0
        self.reward_complete = 1
        self.history = []

        self.field_all = np.array(tData) #np.reshape(npx,[-1,self.width,self.height,self.channel])
        self.test_fields = np.array(vData) #np.reshape(npx_test,[-1,self.width,self.height,self.channel])

        self.reset()

        return self

    def reset(self,isTest=False):
        self.is_overRange = False
        self.done = False
        self.history = []

        if isTest == True:
            self.field = np.array(self.test_fields[random.randint(0,len(self.test_fields) - 1)])
        else:
            index = random.randint(0,len(self.field_all) - 1)
            #print('selectedIndex:' + str(index))
            self.field = np.array(self.field_all[index])

        x = random.randint(0,self.width - 1)
        y = random.randint(0,self.height - 1)
        # ch0のみ
        self.currentTarget = []
        self.currentState = []
        self.currentState.append(x)
        self.currentState.append(y)
        self.currentState.append(self.field[x,y,5])      

        #for i in self.field[x,y]:
        #    self.currentState.append(i)

        #前回との差分を追加(centerも入れる。)
        for j in range(self.additionalChannel):
            self.currentState.append(0)
        self.oldState = np.array(self.currentState)

        #thresholdの設定
        self.set_threashold()

        return self.currentState


    def set_threashold(self, point=None):
        #全行表示する場合
        #np.set_printoptions(threshold=np.inf)

        disp = []
        tmpMax = 0.0
        self.currentMax = 0.0
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                x_list.append(self.field[x,y,5])
            tmpMax = max(x_list)
            if tmpMax > self.currentMax:
                self.currentMax = tmpMax

        self.threshold = self.currentMax * 0.995

        #set targetList
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                a = self.field[x,y,self.channel - 1]
                if self.field[x,y,self.channel - 1] > self.threshold:
                    x_list.append([x,y])
            self.currentTarget.extend(x_list)



    def render(self,episode, step, filePath='', number=0):
        np.set_printoptions(threshold=np.inf,suppress=True)

        self.renderData = np.array([['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□'],
                       ['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□'],
                       ['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□'],
                       ['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□'],
                       ['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□'],
                       ['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□'],
                       ['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□'],
                       ['□','□','□','□','□','□','□','□','□','□','□','□','□','□','□']])

        copy_currentTarget = []

        for copy_currentTarget in self.currentTarget:
            self.renderData[int(copy_currentTarget[1]),int(copy_currentTarget[0])] = '■'

        copy_history = []
        for copy_history in self.history:
            self.renderData[int(copy_history[1]),int(copy_history[0])] = copy_history[2]

        if self.renderData[int(self.currentState[1]),int(self.currentState[0])] == '■':
            self.renderData[int(self.currentState[1]),int(self.currentState[0])] = '◎'
        else:
            self.renderData[int(self.currentState[1]),int(self.currentState[0])] = '○'

        with open(filePath,'a') as f:
            f.write('actNumber:' + str(number) + ',episode:' + str(episode) + ',step:' + str(step) + '\n')
            f.write(str(self.renderData) + '\n')

        np.set_printoptions(threshold=1000,suppress=True)

        return self.get_renderData()

    def get_renderData(self):
        return self.format_array()


    def format_array(self):
        n = len(self.renderData) - 1
        ret = "FIELD_DATA_,"
        for i, x in enumerate(self.renderData):
            if i != 0:
                ret += ' '
            ret += ', '.join(['{}'.format(xx) for xx in x])
            if i != n:
                ret += '\n'
        return ret



    def get_reward(self, actNum):
        reward = self.reward_continue
        is_completed = False

        #0702 stop = done,かつ判定
        if actNum == 4:
            is_completed = True

            if self.currentState[self.index_teacher + 2] > self.threshold:
                reward = self.reward_complete                
            else:
                 reward = self.reward_not_target   
                 
        return reward, is_completed



    def step(self, act):
        tmpState = np.array(self.currentState)
        dummy = 0

        if self.is_overRange == True:
            # print('out of range old')
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, dummy
        
        # range 判定必須
        if act == 0:
            tmp = [tmpState[0],tmpState[1],"↓"]
            self.history.append(tmp)
            tmpState[0] += 1

        elif act == 1:
            tmp = [tmpState[0],tmpState[1],"↑"]
            self.history.append(tmp)
            tmpState[0] -= 1
        elif act == 2:
            tmp = [tmpState[0],tmpState[1],"→"]
            self.history.append(tmp)
            tmpState[1] += 1
        elif act == 3:
            tmp = [tmpState[0],tmpState[1],"←"]
            self.history.append(tmp)
            tmpState[1] -= 1
        elif act == 4:
            tmpState[0] += 0
            tmpState[1] += 0

        # update後の値 0 < x < width , 0 < y < height
        if tmpState[0] <= (self.width-1) and tmpState[0] >= 0 and tmpState[1] <= (self.height-1) and tmpState[1] >= 0:
            self.is_overRange = False
        else:
            # print('out of range')
            self.is_overRange = True
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, dummy

        #ここで内部ステータスを更新する
        nextState = np.zeros(4)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]
        nextState[2] = np.array(self.field[int(tmpState[0]),int(tmpState[1])][0])

        # 差分
        nextState[3] = nextState[3] - tmpState[3]

        self.oldState = np.array(self.currentState)
        self.currentState = np.array(nextState)

        self.reward, self.done = self.get_reward(act)

        #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done, dummy


    #train中のそれぞれのactパラメータ確認用
    def SetDebugDeg(self, x,y):
        debugState = np.array(self.currentState)

        nextState = np.zeros(4)
        nextState[0] = x
        nextState[1] = y
        nextState[2] = np.array(self.field[int(x),int(y)][0])

        nextState[3] = nextState[2] - debugState[2] 

        self.currentState = np.array(nextState)

        self.reward, self.done = self.get_reward(act)

        #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done, dummy
#env EOF