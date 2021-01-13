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
2. update `_data/authors`. Each speaker has an entry in this file. Copy the placeholder from below to create a new entry for your speaker. 
```
Speaker TBD:
  name   : "Speaker TBD"
  avatar : "/assets/images/placeholders/placeholder4.png"
  bio    : "Title TBD"
  eventbrite : ""
  links:
    - label: "Mar 03, 2021"
      icon: "far fa-fw fa-calendar-alt"
      url: "/calendar"
    - label: "14:00 UTC"
      icon: "far fa-fw fa-clock"
      url: "https://www.timeanddate.com/worldclock/converter.html?iso=20210303T140000&p1=1440&p2=224&p3=179&p4=136&p5=676&p6=33&p7=152"
    - label: "Website"
      icon: "fas fa-fw fa-link"
      url: ""
```
- Change `Speaker TBD` in both locations to Firstname Lastname of the speaker.  
- Change the avatar path to the speaker's photo, e.g. `/assets/images/placeholders/first-last.png`.  
- Change bio field to the talk title.  
- If we're still using eventbrite, add the eventbrite link to `eventbrite: "<url>"` (inside quotes)
- Change date and time to correct ones
- Add the speaker's website in the last line to `url: "<website>"`
3. Update their talk page in `_upcoming/`. Files are named according to talk dates and speaker. Placeholder files for each Spring 2021 date have already been created. 
- In the header update the permalink `first-last` to be the actual name; Speaker TBD in both places to be actual First Last (must match `_data/authors.yml` name); and verify the time is correct.
- In the body, replace `...` in the one-liner field with the lolmythesis TLDR
- Replace `Abstract coming soon!` with the abstract body.
- Add the bio at the end: `**Speaker** is to be announced soon.` --> `**Alan** is a 3rd year PhD student...`
- [Optional but nice], rename the file from e.g. `_upcoming/2021-03-03-first-last.md` to have their actual name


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
