The data container contains all datasets available in the reference framework. A dataset will be represented by a set of *entities* and *relations*

## Entities
An *entity* will have:
* a type (e.g., movie, book, person),
* an ID
* a set of properties (e.g., the genre of the movie: "comedy")
* a set of linked entities (e.g., the actor of the movie: the 'person' entity "Tom Cruise"), that can be seen as "particular" properties.

### example
user    1001    [gender=male::city=Barcelona::startts=1394615113000]    []

user    1002    []    []

movie    2001    [genres=drama,action::title=The aviator]    [actor=(person:3002),(person:3001)]

movie     2002    [title=Titanic::genres=comedy::format=HD]     [actor:(person:3001),(person:3004)},director=(person:3003),alias=(movie:2005)]

movie     2005    [title=Titanic,genres=comedy::format=SD]     [actor=(person:3001),(person:3004)},director=(person:3003),alias=(movie:2002)]

movie    2007    [title=Talented Mr Ripley]    [basedon=(book:2101)]

book    2101    [title=Talented Mr Ripley,year=1955]    [author=(person:3005)]

webpage    2201    [title=The Newyork Times,url=http://www.nytimes.com,genres=news]    []

webpage    2202    [title=BBC,url=http://www.bbc.co.uk,genres=news]    []

person    3001    [gender=male,name=Leonardo Di Caprio]    []

person    3002    [gender=female,name=Cate Blanchett]    []

person    3003    [gender=male,name=James Cameron]    []

person    3004    [gender=female,name=Kate Winslet]    []

person    3005    [gender=female,name=Patricia Highsmith] []

## Relations
A *relation* will have:
* a type (e.g., view, ratings,...),
* an ID
* a timestamp
* a set of properties (e.g., the location where the rating was given: "home")
* a set of linked entities (e.g., the user who expressed the rating and the related item), that can be seen as "particular" properties.

###example

WEBPAGE_VIEW    100001    1394616069000    [view_length_seconds=300,subject_cookie=1001_1,location=Barcelona,home]    [subject=(user:1001),object=(item:2201)]

WEBPAGE_VIEW    100002    1394616069000    [view_length_seconds=180,subject_cookie=1002_1]    [subject=(user:1002),object=(item:2202)]

RATING    100003    1394616069000    [rating=5]    [subject=(user:1001)},object=(item:2001)]

RATING    100004    1394616069000    [rating=3]    [subject=(user:1001)},object=(item:2002)]

RATING    100005    1394616069000    [rating=4.5]    [subject=(user:1002)},object=(item:2002)]

## Streams
* Every information should have an explicit timestamp (e.g. The timestamp of entites defines the creation time or the time the entity is mentioned for the first time.
* Algorithms should be able to handle implicitly created entities, that means entities that are mentioned in relations. This is important to start at any position of a stream while replaying a recorded stream.

### unclear 
* What is the syntax for defining entity/relation attributes; is it csv? Can I use a stardard csv parser?
 