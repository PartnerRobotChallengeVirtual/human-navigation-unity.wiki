A list of the settings file is as follows:
1. SIGVerseConfig / HumanNavi / HumanNaviConfig.json
1. SIGVerseConfig / HumanNavi / HumanNaviScore.json

For configuration files of SIGVerse please refer to following website.  
https://github.com/PartnerRobotChallengeVirtual/common-unity/wiki/SettingFiles

<table>
<tr><th> No </th><th> Name </th><th> Type </th><th> Example </th><th> Description </th></tr>
<tr>
  <td> 1 </td><td> maxNumberOfTrials </td><td> int </td><td> 12 </td>
  <td> Max number of the trials </td>
</tr>
<tr>
  <td> 2 </td><td> recoverUsingScoreFile </td><td> bool </td><td> false </td>
  <td> Read HandymanScore.txt or not. <br>
  It is for recovery in case of some failure. <br>
  <strong>true:</strong> Start from the continuation of the score file. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td> 3 </td><td> isGraspableObjects<br>PositionRandom </td><td> bool </td><td> false </td>
  <td> <strong>true:</strong> The positions of graspable objects are decided randomly when executed. <br>
  And outputs EnvironmentInfoXX.json. <br>
  <strong>false:</strong> The positions of graspable objects are decided using EnvironmentInfoXX.json. <br>
  And doesn't output EnvironmentInfoXX.json. </td>
</tr>
<tr>
  <td> 5 </td><td> playbackType </td><td> int </td><td> 1 </td>
  <td> Playback mode <br>
  <strong>1:</strong> Record motions of scene objects. <br>
  <strong>2:</strong> Play the recorded motions. It is debug mode. </td>
</tr>
</table>

# HumanNaviScore.txt

HumanNaviScore.txt is a file recording the score output by the Human Navigation program.  
This file records the score for the first task on the first line and the score for the second task on the second line.

An example of the HumanNaviScore.txt is as follows.

```
70
100
60
20
```

The HumanNaviScore.txt file is fundamentally output to record the score, but a file already including scores can be used to start the next competitive task if recoverUsingScoreFile is **true** in HumanNaviConfig.json.
