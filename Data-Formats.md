# Supported Data Formats

We provide example datasets [here](https://github.com/INK-USC/LEAN-LIFE/tree/master/annotation/test_data)

### NER:

**Import**

* JSON (recommended):
     ```
     {
          "data" : [
               {
                    "text" : "Louis Armstrong the great trumpet player lived in Corona.",
                    "foo"  : "bar",
                    "bar"  : "foo"    
               },
               {
                    "text" : "Spanish Farm Minister Loyola de Palacio had earlier accused Fischler at
                              an EU farm ministers' meeting of causing unjustified alarm through
                              dangerous generalisation.",
                    "foo"  : "foo",
                    "bar"  : "bar"
               },
               ...
          ]
     }
     ```
     * Each entry within `data` must have a key `text`. All other keys will be saved in a metadata dictionary associated with the text
* CSV:
     * Two formats are acceptable (but file must be using utf-8 encoding):
          1. With a header row, a column name must be text. All other columns will be saved in a metadata dictionary associated with the text
          2. No header, single column file with just text

     *  No commas can be in your text, which is why we strongly recommend using our json import process

**Export:**
* JSON:
     ```
     {
          "data": [
               {
                    "doc_id": 25,
                    "text": "Louis Armstrong, the great trumpet player, lived in Corona.",
                    "annotations": [
                         {
                              "annotation_id": 18,
                              "label": "LOC",
                              "start_offset": 52,
                              "end_offset": 58,
                              "explanation": [
                                   "lived in"
                              ]
                         }
                         ...
                    ],
                    "user": 4,
                    "metadata": {"foo" : "bar"}
               }
               ...
          ]
    }
     ```
* CSV:

     * Extended BIO format
     
     | document_id | word      | label | metadata | explanation                 |
     |-------------|-----------|-------|----------|-----------------------------|
     | 1           | Louis     | B-PER | {}       | , the great trumpet player, |
     | 1           | Armstrong | I-PER |          |                             |
     | 1           | ,         | O     |          |                             |

### RE:

**Import:**
* In order to create an RE Project, you must have already have annotated the Named Entities in your documents.

* JSON:
     - Essentially the output of an NER Project
     ```
     {
       "data": [
           {
                 "text": "Louis Armstrong, the great trumpet player, lived in Corona.",
                 "annotations": [
                     {
                           "label": "", # can be empty string, or actual NER label
                           "start_offset": 52,
                           "end_offset": 58
                     }
                     ...
                 ],
                 "metadata": {"foo" : "bar"}
           }
           ...
       ]
     }
     ```

**Export:**
 * JSON:
     ```
     {
          "data": [
               {
                    "doc_id": 25,
                    "text": "Louis Armstrong, the great trumpet player, lived in Corona.",
                    "annotations": [
                         {
                              "annotation_id": 18,
                              "label": "per:occupation",
                              "sbj_start_offset": 0,
                              "sbj_end_offset": 15,
                              "obj_start_offset": 27,
                              "obj_end_offset": 41,
                              "explanation": [
                                   "The token  ','  appears between 'Louis Armstrong' and 'trumpet player'", 
                                   "The token ',' appears to the right of 'trumpet player' by no more than 2 words",
                                   "There are no more than 5 words between 'Louis Armstrong' and 'trumpet player'"
                              ]
                         }
                         ...
                    ],
                    "user": 4,
                    "metadata": {"foo" : "bar"}
               }
               ...
          ]
    }
     ```
* CSV:
     
| document_id | entity_1        | entity_2       | label          | metadata | explanation                                                                                     |
|-------------|-----------------|----------------|----------------|----------|-------------------------------------------------------------------------------------------------|
| 1           | Louis Armstrong | trumpet player | per:occupation | {}       | The token  ','  appears between 'Louis Armstrong' and 'trumpet player':\*:\*:The token ',' ... |
|             |                 |                |                |          |                                                                                                 |
* Where ":\*:\*:" is a separator to split up the string in the explanation column. A workaround for the problem of splitting on ","

### SA
**Import**
* Same as NER formats

**Export**
* JSON:
     ```
     {
          "data": [
               {
                    "doc_id": 25,
                    "text": "Louis Armstrong, the great trumpet player, lived in Corona.",
                    "annotations": [
                         {
                              "annotation_id": 18,
                              "label": "postive",
                              "explanation": [
                                   "The word 'great' appears in the sentence."
                              ]
                         }
                         ...
                    ],
                    "user": 4,
                    "metadata": {"foo" : "bar"}
               }
               ...
          ]
    }
     ```