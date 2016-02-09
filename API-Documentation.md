#Local Database Service API documentation

API endpoint: <https://localdb-introsde.herokuapp.com/ws/people?wsdl>

##Persons

**readPersonList()**  
Gets all the persons

* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readPersonList>
          </m:readPersonList>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readPersonListResponse xmlns:ns2="http://soap.project.introsde/">
                    <people>
                        <idPerson>1</idPerson>
                        <firstname>Lucky</firstname>
                        <lastname>Luke</lastname>
                        <birthdate>1965-02-12</birthdate>
                        <healthProfile>
                        </healthProfile>
                        <goals>
                            <gid>2</gid>
                            <measureName>steps</measureName>
                            <goalName>Daily steps count:</goalName>
                            <value>8000.0</value>
                            <date>2016-01-01</date>
                        </goals>
                        <imageUrl>http://orig06.deviantart.net/5ab9/f/2011/185/3/b/smoking_might_kill_ya_by_theeyzmaster-d3kyhma.png</imageUrl>
                    </people>
                    <people>
                        <idPerson>2</idPerson>
                        <firstname>Charlie</firstname>
                        <lastname>Brown</lastname>
                        <birthdate>1945-01-10</birthdate>
                        <healthProfile>
                        </healthProfile>
                        <goals>
                            <gid>106</gid>
                            <measureName>steps</measureName>
                            <goalName>Daily steps count:</goalName>
                            <value>10000.0</value>
                            <date>2016-02-01</date>
                        </goals>
                        <imageUrl>https://upload.wikimedia.org/wikipedia/fi/b/b4/CharlieBrown.jpg</imageUrl>
                    </people>
                </ns2:readPersonListResponse>
            </S:Body>
        </S:Envelope>


**readPerson()**  
Get single person

* Parameters:    
 * int personId  
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readPerson>
              <personId>1</personId>
          </m:readPerson>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readPersonResponse xmlns:ns2="http://soap.project.introsde/">
                    <person>
                        <idPerson>1</idPerson>
                        <firstname>Lucky</firstname>
                        <lastname>Luke</lastname>
                        <birthdate>1965-02-12</birthdate>
                        <healthProfile>
                            <measures>
                                <mid>2</mid>
                                <date>2016-01-20</date>
                                <measureName>weight</measureName>
                                <value>88.0</value>
                            </measures>
                        </healthProfile>
                        <imageUrl>http://orig06.deviantart.net/5ab9/f/2011/185/3/b/smoking_might_kill_ya_by_theeyzmaster-d3kyhma.png</imageUrl>
                    </person>
                </ns2:readPersonResponse>
            </S:Body>
        </S:Envelope>


**updatePerson()**  
Update person given as parameter

* Parameters:  
 * Person person
 * int personId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:updatePerson>
              <person>
                <firstname>Charles</firstname>
                <lastname>Brown</lastname>
                <birthdate>1950-01-10</birthdate>
                <imageUrl>https://upload.wikimedia.org/wikipedia/fi/b/b4/CharlieBrown.jpg</imageUrl>
            </person>
            <personId>2</personId>
          </m:updatePerson>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:updatePersonResponse xmlns:ns2="http://soap.project.introsde/">
                    <updatedPerson>
                        <idPerson>2</idPerson>
                        <firstname>Charles</firstname>
                        <lastname>Brown</lastname>
                        <birthdate>1950-01-10</birthdate>
                        <imageUrl>https://upload.wikimedia.org/wikipedia/fi/b/b4/CharlieBrown.jpg</imageUrl>
                    </updatedPerson>
                </ns2:updatePersonResponse>
            </S:Body>
        </S:Envelope>


**createPerson()**  
Create person given as parameter

* Parameter:
 * Person person
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:createPerson>
              <person>
                <firstname>Dummy</firstname>
                <lastname>Test</lastname>
                <birthdate>1990-01-10</birthdate>
            </person>
          </m:createPerson>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:createPersonResponse xmlns:ns2="http://soap.project.introsde/">
                    <newPerson>
                        <idPerson>5</idPerson>
                        <firstname>Dummy</firstname>
                        <lastname>Test</lastname>
                        <birthdate>1990-01-10</birthdate>
                    </newPerson>
                </ns2:createPersonResponse>
            </S:Body>
        </S:Envelope>


**deletePerson()**  
Delete person by given person id

* Parameters:  
 * int personId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:deletePerson>
              <personId>5</personId>
          </m:deletePerson>
        </soap:Body>
        </soap:Envelope>

* Sample output 

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:deletePersonResponse xmlns:ns2="http://soap.project.introsde/">
                    <deletedValue>true</deletedValue>
                </ns2:deletePersonResponse>
            </S:Body>
        </S:Envelope>


##Measures

**readPersonMeasureHistory()**  
Gets the measure history of single measure from person

* Parameters:  
 * int personId
 * String measureType
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readPersonMeasureHistory>
              <personId>1</personId>
              <measureType>steps</measureType>
          </m:readPersonMeasureHistory>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readPersonMeasureHistoryResponse xmlns:ns2="http://soap.project.introsde/">
                    <measurehistory>
                        <mid>320</mid>
                        <date>2016-02-02</date>
                        <measureName>steps</measureName>
                        <value>9000.0</value>
                    </measurehistory>
                    <measurehistory>
                        <mid>323</mid>
                        <date>2016-02-04</date>
                        <measureName>steps</measureName>
                        <value>7600.0</value>
                    </measurehistory>
                    <measurehistory>
                        <mid>366</mid>
                        <date>2016-02-05</date>
                        <measureName>steps</measureName>
                        <value>10100.0</value>
                    </measurehistory>
                </ns2:readPersonMeasureHistoryResponse>
            </S:Body>
        </S:Envelope>


**readMeasureTypes()**  
Get all measure types

* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readMeasureTypes>
          </m:readMeasureTypes>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readMeasureTypesResponse xmlns:ns2="http://soap.project.introsde/">
                    <measuretypes>weight</measuretypes>
                    <measuretypes>steps</measuretypes>
                    <measuretypes>calories</measuretypes>
                    <measuretypes>sleep</measuretypes>
                </ns2:readMeasureTypesResponse>
            </S:Body>
        </S:Envelope>

**readPersonMeasure()**  
Get single measure from person

* Parameters:  
 * int personId
 * String measureType
 * int measureId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readPersonMeasure>
            <personId>1</personId>
            <measureType>steps</measureType>
            <measureId>366</measureId>
          </m:readPersonMeasure>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readPersonMeasureResponse xmlns:ns2="http://soap.project.introsde/">
                    <measure>
                        <mid>366</mid>
                        <date>2016-02-05</date>
                        <measureName>steps</measureName>
                        <value>10100.0</value>
                    </measure>
                </ns2:readPersonMeasureResponse>
            </S:Body>
        </S:Envelope>

**createPersonMeasure()**  
Create new measure for person

* Parameters:  
 * int personId
 * Measure measure
 * String measureType
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:createPersonMeasure>
                <personId>1</personId>
                <measure>
                    <value>9000</value>
                </measure>
                <measureType>steps</measureType>
          </m:createPersonMeasure>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:createPersonMeasureResponse xmlns:ns2="http://soap.project.introsde/">
                    <newMeasure>
                        <mid>836</mid>
                        <date>2016-02-08</date>
                        <measureName>steps</measureName>
                        <value>9000.0</value>
                    </newMeasure>
                </ns2:createPersonMeasureResponse>
            </S:Body>
        </S:Envelope>

**removeMeasure()**  
Remove measure by id

* Parameters:  
 * int personId
 * int measureId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:removeMeasure>
                <measureId>836</measureId>
                <personId>1</personId>
          </m:removeMeasure>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:removeMeasureResponse xmlns:ns2="http://soap.project.introsde/">
                    <deletedMeasure>true</deletedMeasure>
                </ns2:removeMeasureResponse>
            </S:Body>
        </S:Envelope>


##Goals

**readPersonGoals()**  
Get all person goals

* Parameters:  
 * int personId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readPersonGoals>
                <personId>1</personId>
          </m:readPersonGoals>
        </soap:Body>
        </soap:Envelope>

* Sample output
    
        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readPersonGoalsResponse xmlns:ns2="http://soap.project.introsde/">
                    <personGoals>
                        <gid>2</gid>
                        <measureName>steps</measureName>
                        <goalName>Daily steps count:</goalName>
                        <value>8000.0</value>
                        <date>2016-01-01</date>
                    </personGoals>
                    <personGoals>
                        <gid>3</gid>
                        <measureName>calories</measureName>
                        <goalName>Daily calories less than:</goalName>
                        <value>2000.0</value>
                        <date>2016-01-01</date>
                    </personGoals>
                </ns2:readPersonGoalsResponse>
            </S:Body>
        </S:Envelope>

**readPersonGoalsByMeasure()**  
Get all person goals from specific measure

* Parameters:  
 * int personId
 * String measureType
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readPersonGoalsByMeasure>
              <personId>1</personId>
              <measureType>steps</measureType>
          </m:readPersonGoalsByMeasure>
        </soap:Body>
        </soap:Envelope> 

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readPersonGoalsByMeasureResponse xmlns:ns2="http://soap.project.introsde/">
                    <personMeasureGoals>
                        <gid>2</gid>
                        <measureName>steps</measureName>
                        <goalName>Daily steps count:</goalName>
                        <value>9000.0</value>
                        <date>2016-01-01</date>
                    </personMeasureGoals>
                </ns2:readPersonGoalsByMeasureResponse>
            </S:Body>
        </S:Envelope>        
    
**readSingleGoal()**  
Get single goal from person

* Parameters:  
 * int personId
 * int goalId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readSingleGoal>
                <personId>1</personId>
                <goalId>2</goalId>
          </m:readSingleGoal>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readSingleGoalResponse xmlns:ns2="http://soap.project.introsde/">
                    <singleGoal>
                        <gid>2</gid>
                        <measureName>steps</measureName>
                        <goalName>Daily steps count:</goalName>
                        <value>8000.0</value>
                        <date>2016-01-01</date>
                    </singleGoal>
                </ns2:readSingleGoalResponse>
            </S:Body>
        </S:Envelope> 

**createPersonGoal()**  
Create new goal for person

* Parameters:    
 * Goal goal
 * int personId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:createPersonGoal>
            <goal>
                <goalName>Daily steps count:</goalName>
                <value>8000</value>
            </goal>
            <personId>1</personId>
          </m:createPersonGoal>
        </soap:Body>
        </soap:Envelope>

* Sample output 

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:createPersonGoalResponse xmlns:ns2="http://soap.project.introsde/">
                    <newGoal>
                        <gid>110</gid>
                        <measureName>steps</measureName>
                        <goalName>Daily steps count:</goalName>
                        <value>8000.0</value>
                        <date>2016-02-08</date>
                    </newGoal>
                </ns2:createPersonGoalResponse>
            </S:Body>
        </S:Envelope>
    
**updatePersonGoal()**  
Update person goal

* Parameters:    
 * int personId
 * Goal goal
 * int goalId
* Sample input

         <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:updatePersonGoal>
            <goal>
                <value>10000</value>
            </goal>
            <goalId>110</goalId>
            <personId>1</personId>
          </m:updatePersonGoal>
        </soap:Body>
        </soap:Envelope>

* Sample output

         <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:updatePersonGoalResponse xmlns:ns2="http://soap.project.introsde/">
                    <updatedGoal>
                        <gid>110</gid>
                        <measureName>steps</measureName>
                        <goalName>Daily steps count:</goalName>
                        <value>10000.0</value>
                        <date>2016-02-08</date>
                    </updatedGoal>
                </ns2:updatePersonGoalResponse>
            </S:Body>
        </S:Envelope>
    
**removeGoal()**  
Delete goal

* Parameters:  
 * int personId
 * int goalId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:removeGoal>
            <goalId>110</goalId>
            <personId>1</personId>
          </m:removeGoal>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:removeGoalResponse xmlns:ns2="http://soap.project.introsde/">
                    <deletedGoal>true</deletedGoal>
                </ns2:removeGoalResponse>
            </S:Body>
        </S:Envelope> 
    
**readGoalTypes()**  
Read goal types

* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readGoalTypes>
          </m:readGoalTypes>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readGoalTypesResponse xmlns:ns2="http://soap.project.introsde/">
                    <goaltypes>Daily steps count:</goaltypes>
                    <goaltypes>Daily calories less than:</goaltypes>
                    <goaltypes>Sleep more than:</goaltypes>
                </ns2:readGoalTypesResponse>
            </S:Body>
        </S:Envelope>

## Timeline

**readPersonTimelines()**  
Get whole timeline of person

* Parameters:  
 * int personId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readPersonTimelines>
              <personId>1</personId>
          </m:readPersonTimelines>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readPersonTimelinesResponse xmlns:ns2="http://soap.project.introsde/">
                    <personTimelines>
                        <date>2016-02-03</date>
                        <JSONString>{'goalReached':true,'mediaType':'joke','id':439,'categories':[],'joke':'Lucky Luke can kick through all 6 degrees of separation, hitting anyone, anywhere, in the face, at any time.','measureType':'sleep'}</JSONString>
                        <timelineId>24</timelineId>
                    </personTimelines>
                    <personTimelines>
                        <date>2016-02-03</date>
                        <JSONString>{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}</JSONString>
                        <timelineId>1</timelineId>
                    </personTimelines>
                </ns2:readPersonTimelinesResponse>
            </S:Body>
        </S:Envelope>

**readSingleTimeline()**  
Get one timeline object

* Parameters:  
 * int personId
 * int timelineId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:readSingleTimeline>
              <personId>1</personId>
              <timelineId>1</timelineId>
          </m:readSingleTimeline>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:readSingleTimelineResponse xmlns:ns2="http://soap.project.introsde/">
                    <singleTimeline>
                        <date>2016-02-03</date>
                        <JSONString>{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}</JSONString>
                        <timelineId>1</timelineId>
                    </singleTimeline>
                </ns2:readSingleTimelineResponse>
            </S:Body>
        </S:Envelope> 

**createPersonTimeline()**  
Create new timeline object

* Parameters:  
 * int personId
 * Timeline tl
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:createPersonTimeline>
              <personId>1</personId>
                    <timeline>
                        <JSONString>{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}</JSONString>
                    </timeline>
          </m:createPersonTimeline>
        </soap:Body>
        </soap:Envelope> 

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:createPersonTimelineResponse xmlns:ns2="http://soap.project.introsde/">
                    <newTimeline>
                        <date>2016-02-08</date>
                        <JSONString>{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}</JSONString>
                        <timelineId>387</timelineId>
                    </newTimeline>
                </ns2:createPersonTimelineResponse>
            </S:Body>
        </S:Envelope>

**removeTimeline()**  
Delete timeline object

* Parameters:  
 * int personId
 * int timelineId
* Sample input

        <soap:Envelope
        xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
        soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
          <soap:Body xmlns:m="http://soap.project.introsde/">
          <m:removeTimeline>
              <timelineId>387</timelineId>
              <personId>1</personId>
          </m:removeTimeline>
        </soap:Body>
        </soap:Envelope>

* Sample output

        <?xml version='1.0' encoding='UTF-8'?>
        <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
            <S:Body>
                <ns2:removeTimelineResponse xmlns:ns2="http://soap.project.introsde/">
                    <deletedTimeline>true</deletedTimeline>
                </ns2:removeTimelineResponse>
            </S:Body>
        </S:Envelope> 
