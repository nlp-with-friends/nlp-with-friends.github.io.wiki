# Instructions for updating the website! 
Steps for [before talk](#before-talk) & [after talk](#after-talk).  
💜 -Liz

# Before Talk

There are two parts here -- one, once you have the speaker info, and two, when the talk is the next one up. 
These are all the files that will need to be touched (eventually), paths relative to the `nlp-with-friends.github.io` dir. 
- assets/images/speakers/
- _data/authors.yml
- _upcoming
- _config.yml

## First: when you're adding info before the talk (3 steps)
1. put the speaker photo into `assets/images/speakers/`
2. update `_data/authors.yml`. Each speaker has an entry in this file. There may be a placeholder for the talk date in this file already -- if not copy from below to create a new entry for your speaker. 
```
Speaker TBA:
  home   : "/speakers/speaker-tba"
  name   : "Speaker TBA"
  avatar : "/assets/images/placeholders/placeholder3.png"
  bio    : "Title TBA"
  links:
    - label: "Sept 22, 2021"
      icon: "far fa-fw fa-calendar-alt"
      url: "/calendar"
    - label: "Time TBA"
      icon: "far fa-fw fa-clock"
      url: ""
    - label: "Website"
      icon: "fas fa-fw fa-link"
      url: ""
```
- Change `Speaker TBA` in both locations to Firstname Lastname of the speaker.  
- Change the avatar path from a placeholder smiley to the speaker's photo you just added, e.g. `/assets/images/placeholders/first-last.png`.  
- Change bio field to the talk title 
- Change date and time to correct ones, and in the url field for time, add a [timeconverter site link](https://www.timeanddate.com/worldclock/converter.html?iso=20210805T140000&p1=1440&p2=224&p3=179&p4=304&p5=195&p6=676&p7=176&p8=33&p9=248&p10=152) for the correct date+time
- Add the speaker's website in the last line to `url: "<website>"`
3. Create/update their talk page. If a page hasn't already been created in `_upcoming/` for this speaker, copy the placeholder file `_upcoming/speaker-tba.md` to `_upcoming/first-last.md` 
- In the header update the permalink `first-last` to be the actual name; Speaker TBA in both places to be actual First Last (must match `_data/authors.yml` name); and verify the time is correct and there's a timeconverter link.
- In the body, replace `...` in the one-liner field with the lolmythesis TLDR
- Replace `Abstract coming soon!` with the abstract body.
- Add the bio at the end: `**Speaker** is ...` --> `**Alan** is a 3rd year PhD student...`


## Second: when the talk is the next one (2 steps)
1. open `_config.yml`. ctrl+f for `author:` (it's on line 80). change the name from the prev speaker to the next speaker (must match entry in `_data/authors`). Does _not_ go in quotes
2. open `_data/authors`. delete line `  next   : yes` from previous speaker and add to the next speaker (again no quotes)

***

# After Talk (2 steps)

1. mv talk file from `_upcoming/` to `_past/`
2. add any presentation materials and youtube video url if applicable. To do so, copy paste the below formatting to the end of the talk page, and replace urls with the relevant ones for the talk. I like to put the youtube links from within the [NLP with Friends playlist](https://www.youtube.com/playlist?list=PL0zsOCvKa2iEqmPV6WGhjuP-tsrUy102C) but it's not necessary and don't worry about it if you don't :) 
```
#### Presentation Materials
<i class="fas fa-fw fa-video"></i> [Talk Video](https://www.youtube.com/watch?v=27eWB8IYc1A&list=PL0zsOCvKa2iEqmPV6WGhjuP-tsrUy102C&index=1){:target="_blank"}
<i class="fas fa-fw fa-file-pdf"></i> [Talk Slides](https://drive.google.com/file/d/1owq2nenNOfh1u87M-ZxS_iHHtZLhBx5v/view?usp=sharing){:target="_blank"}
<i class="fas fa-fw fa-blog"></i> [Blog Post](https://lena-voita.github.io/posts/mdl_probes.html){:target="_blank"}
```

![success-kid](https://farm2.staticflickr.com/1243/1285612321_8cc0c9a461_z.jpg)
