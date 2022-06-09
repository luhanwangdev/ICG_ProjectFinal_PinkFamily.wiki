Welcome to the ICG_ProjectFinal_G3 wiki!  
Project Link: https://drive.google.com/drive/folders/1dtbU0Ca285Dfq-ll6fJojDzH4UCxqMlr  
WebGL: https://homepage.ntu.edu.tw/~r10521523/
# Pink Family
## Introduction
In the beginning,there is a simple background information about our game. "In 6000 AD,human move to a planet which is full of some power  gems. However, there are evil alien named _**Peppa Pig**_ who will enter power gems tower which is build by human and even attact human. So we need to get power gems and protect us from being attact by _**Peppa Pig**_."  
<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E9%96%8B%E5%A0%B4%E5%8B%95%E7%95%AB.gif" width="480">  
### Mode  
_**Special Force**_ : Is to shoot _**Peppa Pigs**_ in order to protect the power gems tower.  
_**Sapper**_ : To drive a tower crane put every _**Peppa Pigs**_ which want to enter the power gems tower to the jail.  
_**Survive**_ : Go to collect the power gems and avoid being attacked by _**Peppa Pigs**_ and killed.
### Back Ground Music  
There are several BGM during the playing.
* First, the scene is brought into the matching music above the feild, as if taking a helicopter to the battlefield.
* And there are different mode to choose which contain with different BGM. 
* For example, _**Special Force**_ is a kind of battling music, and there is a special sound effect when the gun is fired.
* For _**Survive**_ is a kind of nervous music, and you can even hear _**Peppa Pigs'**_ voice when they near you.
* Last but not least, we also have two different kinds of BGM while GameOver or Complete.  
## Mode 1: _Special Force_
### Introduction
In the beginning, you are a soldier in the center of the feild,and _**Peppa Pigs**_ keep landing and move forward to power gems tower. You have to shoot them die in order to protect the tower and yourself. But you have only three lives, so be careful while playing.  
### Point Counting
Your initial score is **zero**, and sevral _**Peppa Pigs**_ will land here and begin to move to power gem tower. And you should keep shooting with your **mouse**, each time you get **10 points** while killing one _**Peppa Pig**_ and take you **one life** while one _**Peppa Pig**_ enter the power gem tower. After you lose all **three lives**, the game will end and show your final score.     
### Special Function
**1. Shooting with fire bullets**  
   _Notice: The fire bullet is a kind of elastic ball , it can bounce between the Rigid Body. Pigs will catch fire whenever they are hit by a fire bullet from the catapult._  

<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E5%B0%84%E6%93%8A.gif" width="480">  
   
```
private void OnCollisionEnter(Collision collision)
    {
        if(collision.gameObject.tag == "Pig")
        {
            collision.gameObject.GetComponent<SkinnedMeshRenderer>().material.color = Color.red;
            if (collision.gameObject.GetComponent<WalkingPath>().Dead == false)
                Killed_count++;
            collision.gameObject.GetComponent<WalkingPath>().Dead = true;
            collision.gameObject.GetComponent<WalkingPath>().MoveSpeed = 0f; //No Move Pig
            collision.gameObject.transform.GetChild(0).gameObject.SetActive(true); //Burn Pig
            //Debug.Log(count);
        }
            Invoke("Destroy_Bullet", 1f);
    }

    void Destroy_Bullet()
    {
        Destroy(this.gameObject);
    }
```
**2. Health Update**  

```
void HeartUpdate()
    {
        Arrive_count = WalkingPath.Arrive_count;
        if(Arrive_count == 1)
        {
            m_Heart3.GetComponent<SpriteRenderer>().color = Color.black;
            if(ForSoundOneShot)
                this.GetComponent<AudioSource>().PlayOneShot(m_MinusHeart, 1f);
            ForSoundOneShot = false;
        }
        else if (Arrive_count == 2)
        {
            m_Heart2.GetComponent<SpriteRenderer>().color = Color.black;
            if (!ForSoundOneShot)
                this.GetComponent<AudioSource>().PlayOneShot(m_MinusHeart, 1f);
            ForSoundOneShot = true;
        }
        else if (Arrive_count == 3)
        {
            m_Heart1.GetComponent<SpriteRenderer>().color = Color.black;
            ForSoundOneShot = true;
            if (ForSoundOneShot)
                this.GetComponent<AudioSource>().PlayOneShot(m_MinusHeart, 1f);
            ForSoundOneShot = false;
        } 
    }
```
**3. Detect Peppa Pigs**  

```
void DetectObject()
    {
        Ray ray = new Ray(m_Zoom.transform.position, this.transform.forward);
        RaycastHit hit;

        if (Physics.Raycast(ray, out hit))
        {
            if (m_DetectedObject == hit.collider.gameObject)
                return;
             
            RecoverDetectedObject();

            if (hit.collider.tag == "Pig")
            {
                SkinnedMeshRenderer renderer = hit.collider.GetComponent<SkinnedMeshRenderer>();
                if (renderer != null)
                {
                    renderer.material.color = Color.blue;
                    m_DetectedObject = hit.collider.gameObject;
                }
            }
        }
        else
        {
            RecoverDetectedObject();
        }
    }

    void RecoverDetectedObject()
    {   
        if (m_DetectedObject != null)
        {
            m_DetectedObject.GetComponent<SkinnedMeshRenderer>().material.color = Color.white;
            m_DetectedObject = null;
        }
    }
```
**4. Game Over**   

<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E5%B0%84%E6%93%8A%E6%AD%BB%E4%BA%A1.gif" width="480">   

## Mode 2: _Sapper_
### Introduction
You are the operator of a tower crane, your task is to protect the power gems tower from four _**Peppa Pigs**_ on the field, and to catch at least one of them before they enter the tower, put them in jail and burn them, so you can succeed.  
### Point Counting
Your initial score is **0**, and there are four _**Peppa Pigs**_ landing in the feild and move to the power gem tower. You have to control **tower crane** to grab _**Peppa Pigs**_ and throw them in to the **fire jail**, each time you get **25 points**. If all of the Peppa Pigs arrive the Power Tower, you will loss the game.
### Special Function  
**1. Change Camera to catch _**Peppa Pigs**_ easily**  

<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E6%8A%93%E8%B1%AC%E9%96%8B%E5%A7%8B.gif" width="480">

**2. Catch at least one _**Peppa Pig**_ into the jail to win the game**  

<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E6%8A%93%E8%B1%AC%E7%8D%B2%E5%8B%9D.gif" width="480">

## Mode 3: _Survive_
### Introduction
You are a space warrior who collects power gems, but there are many _**Peppa Pigs**_ guarding the ancient city, so you must collect four power gems in the ancient city within the time limit of two minutes and without being attacked and die, and finally walk to the central altar to accomplish the task. 
### Point Counting
Your initial score is **100**, each time you get one power gem you get **10 points**, and you will become invincible for **10 sec** that _**Peppa Pigs**_ get away from you, and you can even get **10 points** while you hit _**Peppa Pigs**_.However, in usual time, _**Peppa Pigs**_ detect you in a certain range, when it detect you it will become _blue_ and attack you to minus you **20 points**. If your **score drops to zero** or the **2-minutes time limit espires** , you're dead; If you get **four power gems** and finally reach the **altar** which is in the middle of the ancient city with your score is higher than 0, you win the game.   
### Special Function
**1. Start the game below the stair and start finding power gems**   

<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E7%94%9F%E5%AD%98%E9%96%8B%E5%A7%8B.gif" width="480">  

**2. Attack by _**Peppa Pigs**_ too many times and die**  

<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E7%94%9F%E5%AD%98%E6%AD%BB%E4%BA%A1.gif" width="480">

**3. Finally collect four power gems and move to altar and win**  

<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E7%94%9F%E5%AD%98%E5%8B%9D%E5%88%A9.gif" width="480">

### Whole map traveling
<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E5%9C%B0%E5%9C%96%E5%B0%8E%E8%A6%BD1.gif" width="480">  
<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E5%9C%B0%E5%9C%96%E5%B0%8E%E8%A6%BD2.gif" width="480">  
<img src="https://github.com/r10521523/ICG_ProjectFinal_G3/blob/master/gif/%E5%9C%B0%E5%9C%96%E5%B0%8E%E8%A6%BD3.gif" width="480">   
 
# Works Assignment
## Works for 王律涵
* Mode 1  
* Canvas Refresh( Button refresh, Mode Panel )     
* Animation( Timeline )  
* Audio  
* Game Integration  
## Works for 張奕棠
* Mode 3  