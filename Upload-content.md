# Create Data set
To upload content to the similarity-annotator running on UPF servers first ask @oriolromani or @andrebola to create a DataSet object for you data in the DB.

# Create .json files with the Data Set description
In order to upload your sounds to the web you have to create a .json files to describe where the sounds are stored in /mtg-shared, which exercises have to be created and which is the reference sound of the exercise. 
Optionally you can specify which tiers have to be created for each exercise.

### Data set description file format
The data set description file must be a .json file and has to be placed in the root directory of the data set.
 
```
{
  "exercise 1": {
                  "name": "exercise name to be shown in the website",

                  "recs": [ {
                              "_id": "sound 1 identifier",
                              "path": "sound file path 1"
                            },
                            {
                              "_id": "sound 2 identifier",
                              "path": "sound file path 2"
                            }
                           ...
                          ],

                  "ref_media": "path to the reference sound of the exercise",

                  "tiers": {
                            "tier name": {
                                            "point_annotations": "any string or number",
                                            "special_parent_tier": "special_tier_name",
                                            "parent_tier": "parent_tier_name"
                                            }
                             ...
                            }
                  }
    ...
}
```

# Run the script
The script has to run on the server.
```
ssh to asplab-web1.s.upf.edu

cd /asplab-configuration/similarity-annotator

docker-compose run --rm web python manage.py upload_sounds_from_camut data_set_name path_to_data_set description_file username 
```

