# This guide will teach you how to install ArcGPT Python on Windows (linux instructions soon)

- Step 1, download [Git](https://git-scm.com/downloads/win), [Python 3.13](https://www.python.org/downloads/) or later.
- Step 2, clone the ArcGPT Repository by doing ``git clone https://github.com/arc360alt/ArcGPT.git``
- Step 3, CD into the ArcGPT folder you just cloned by doing ``cd ArcGPT``
- Step 4, Now you need to install the required dependencies by doing this command ``pip install -r requirements.txt`` (Make Shure your CD'd into the ArcGPT DIR or else this will not work)
- Step 5, finally, start ArcGPT by doing ``python aiadvanced.py``

# Linux Instructions
- Follow all of those instructions, but before you do Step 4, (so CD into ArcGPT and stop there) You need to create a venv by doing the following: ``python -m venv venv`` then do ``source venv/bin/activate``
- MAKE SHURE FOR ALL OF THOSE STEPS YOUR CD INTO ARCGPT AFTER THE GIT CLONE!!!
- Then after you see a (venv) before your terminal name, you can continue onto step 4.

(You need to create a venv because when you usually install pip the package manager you install it whith manages pips stuff, and pip don't like that, so you godda create a Virtual Environment, or a Venv)