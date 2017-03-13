# Create Data set:
To upload content to the similarity-annotator running on UPF servers first ask @oriolromani or @andrebola to create a DataSet object for you data in the DB.

# Create .json files with the Data Set description:
In order to upload your sounds to the web you have to create some .json files to describe where the sounds are stored in /mtg-shared, which exercises have to be created and which is the reference sound of the exercise. 
Optionally, a .json file describing the tiers for each exercise, the different dimensions and other can also be created.

## Data set description file format
The data set description file must be a .json file and has to be placed in the root directory of the data set.
 
```
{'_exercise identifier 1_':
    
   {'name': '_exercise name to be shown in the website_'

    'recs': [  {'_id': '_sound 1 identifier_',
                'path': '_sound file path 1_'
                },

               {'_id': '_sound 2 identifier_',
                'path': '_sound file path 2_'
                }
              ...
             ],

    'ref_media': '_path to the reference sound of the exercise_'
    } ,
  ...

}
```
