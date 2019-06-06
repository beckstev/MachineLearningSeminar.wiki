## Repo structure 
We should use the following strucutre for our repo.
__Bold words__ are directorys and the whitespaces indicates the depth of the file, for example the path of `evaluate_traning.py` is `./MLSeminar/dog_classifier/evaluate/evaluate_training.py`.
- __MachineLearningSeminar/__ (git repo)       
     - setup.py
     - __Folien/__
     - __dataset/__ (included in .gitignore)

     - __scripts/__  
                  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; dataset.py  
                  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; evaluate.py
     - __dog_classifier/__  
                  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  __evaluate/__  
                   &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;                  evaluate_training.py  
                 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  __io__/  
                 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;                    generate_dataset.py     

## Argparse 
We should consider to use the [python package](https://docs.python.org/3/library/argparse.html) `argparse` for our scripts. Argparse allows us to pass a python script arguments.