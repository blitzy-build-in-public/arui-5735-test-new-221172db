# 1. Value Delivered

Your team now has the greeting it asked for, finished and ready: whoever runs it gets `Welcome to Blitzy` on the first line of output and a clean, successful finish, with nothing to install, configure or supply beforehand. Building it yourselves would have held one of your engineers for 0.4 working days — and working with an AI coding assistant, that engineer would have been held for every one of those hours, starting the work, steering it and checking what came back. Your engineers were free for other work while Blitzy built this, with the plan approved before and the pull request ready to review after.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 172px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>3</b>engineer-hours"] ~~~ tile1["<b>$300</b>cost avoided"] ~~~ tile2["<b>1 hour</b>Blitzy run time"]
```

**Who the work holds, and for how long.** One block is one engineer for one calendar day.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "gantt": {"displayMode": "compact", "useWidth": 600, "barHeight": 16, "barGap": 0, "topPadding": 28, "leftPadding": 184, "rightPadding": 28, "gridLineStartPadding": 4, "fontSize": 15, "sectionFontSize": 15, "topAxis": true}, "themeVariables": {"taskBkgColor": "#2D1C77", "activeTaskBkgColor": "#5B39F3", "taskTextOutsideColor": "#333333", "taskTextDarkColor": "#333333", "sectionBkgColor": "#FFFFFF", "altSectionBkgColor": "#FFFFFF", "sectionBkgColor2": "#FFFFFF", "titleColor": "#333333", "textColor": "#666666"}, "themeCSS": ".task { stroke: #FFFFFF; stroke-width: 2px; rx: 3px } .active0 { stroke-width: 0 } .taskText, .taskTextOutsideRight, .taskTextOutsideLeft, .grid .tick, .grid ~ .grid .domain { display: none } .grid .domain { display: block; stroke: #FFFFFF; stroke-width: 3000px } .grid ~ .grid .tick { display: block } .grid .tick line { stroke: #E4DEFD } .grid .tick text { font-size: 12px; transform: translateY(-5px) } .activeText0 { display: block } .activeText0:not(.taskTextOutsideRight) { fill: #FFFFFF !important } .sectionTitle0 { transform: translateX(-10px) } .task1 { transform: translateY(8px) } .task2 { transform: translateY(16px) } .task3 { transform: translateY(24px) } .sectionTitle1 { transform: translate(-10px, 8px) } .sectionTitle2 { transform: translate(-10px, 16px) } .sectionTitle3 { transform: translate(-10px, 24px) }"}}%%
gantt
    dateFormat YYYY-MM-DD
    axisFormat Day %-d
    tickInterval 1day
    weekday monday
    todayMarker off
    section Blitzy, 0.1 days
    none of your engineers :active, 2001-01-01, 2.3h
    section 1 engineer, 0.5 days
    held :2001-01-01, 11.9h
```

That freedom is what a team with other work waiting gains from a delivery like this: 0.4 working days of one engineer's attention stayed with the work only they can do, and the greeting arrived checked rather than queued behind it.

# 2. What You Can Do Now

Your greeting is available on demand. Run it and it answers with exactly the words you asked for, on one line, and finishes successfully; nothing is printed around them, so the greeting can be read as it stands, without anyone having to strip or interpret it. It asks nothing of the machine it runs on — no arguments, no input, no files, no network, no environment settings — so it behaves the same wherever a Python 3 interpreter is present.

**Completed hours by capability.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "xyChart": {"width": 600, "height": 38, "showDataLabel": true, "showDataLabelOutsideBar": true, "plotReservedSpacePercent": 45, "xAxis": {"labelFontSize": 15, "labelPadding": 8, "showTick": false, "axisLineWidth": 1}, "yAxis": {"showLabel": false, "showTick": false, "showTitle": false, "showAxisLine": false}}, "themeVariables": {"xyChart": {"backgroundColor": "#FFFFFF", "plotColorPalette": "#5B39F3", "xAxisLabelColor": "#333333", "xAxisLineColor": "#C9C2E8", "dataLabelColor": "#333333"}}, "themeCSS": ".left-axis text { font-size-adjust: 0.52 } .bar-plot-0 text { font-size: 15px; font-weight: 600 } .bar-plot-0 rect { rx: 2px }"}}%%
xychart-beta horizontal
    x-axis ["Run the greeting on demand"]
    y-axis 0 --> 4
    bar [3]
```

| Capability | What it gives you | Hours | Value |
|---|---|---|---|
| Run the greeting on demand | Whoever runs it gets `Welcome to Blitzy` as one clean line of output and a successful finish. There is nothing to install, configure or supply first, so the greeting works the moment it is run. | 3 | $300 |

# 3. What Is On Your Branch

Everything this delivery bills for — 1 line in total — is production code: the program your people run. That gives whoever maintains this repository something they can account for in full at a glance. The greeting is held as one plain statement of Python with no import, no configuration, no stored data and no state carried between runs, so there is nothing hidden behind it to keep in step with anything else, and a future maintainer reads the whole of it in a moment and knows precisely what it does.

Billed lines count code, comments and removed lines; blank lines are not billed.

| Category | Files | Code | Comments | Removed | Blank |
|---|---|---|---|---|---|
| Production code | 1 | 1 | 0 | 0 | 0 |

# 4. How It Was Proven

The work reaches you already checked, and that checking is inside the 3 hours of completed work rather than left for your team: the testing, review and corrections your own engineers would otherwise have done are part of what this delivery spared them. Six reviews read the delivered work against the plan for it, and three test runs exercised the greeting the way the person who runs it does, observing what it writes and how it ends. What those checks established is what anyone relying on this greeting needs to hold true: the output is exactly `Welcome to Blitzy`, on one line with nothing printed beside it; the run ends in success and writes nothing to the error stream; and it reads no arguments, no input, no file, no network and no environment setting, so nothing about its surroundings changes what it produces. The checks also showed it behaving identically with an empty environment and isolated from installed packages, so it depends on nothing but the Python 3 interpreter itself.

**How the work was checked.**

```mermaid
%%{init: {"theme": "base", "fontFamily": "Inter, Segoe UI, Helvetica, Arial, sans-serif", "layout": "dagre", "htmlLabels": true, "flowchart": {"theme": "base", "look": "classic", "htmlLabels": true, "padding": 3, "nodeSpacing": 16, "rankSpacing": 22, "diagramPadding": 2, "wrappingWidth": 200}, "themeVariables": {"fontSize": "15px", "primaryColor": "#F4F1FE", "primaryTextColor": "#333333", "primaryBorderColor": "#F4F1FE", "lineColor": "#5B39F3"}, "themeCSS": ".nodeLabel { display: block; box-sizing: border-box; width: 172px; padding: 10px 0 } .nodeLabel b { display: block; font-size: 28px; line-height: 34px; font-weight: 600; color: #5B39F3 }"}}%%
flowchart LR
    tile0["<b>6</b>reviews"] --> tile1["<b>3</b>test runs"]
```

# 5. How We Calculated This

Every figure below can be traced to its basis and recalculated with your own rates.

- **Hours — 3.** What an engineer working with an AI coding assistant would need for the completed work, with its testing, review and corrections included. These are the completed hours the Project Guide states for the finished capability.
- **Cost avoided — $300.** Those 3 hours at $100 an hour. This is the engineering cost avoided, before the price of Blitzy.
- **Working time — 0.4 working days.** Those 3 hours for one engineer who works 8 hours a day, 40 hours a week and 2,080 hours a year. Working days count no weekends; the calendar days in the comparison do.
- **Engineers tied up and calendar days.** A team divides its work evenly among its engineers, and each engineer works 8 hours a day on 5 of every 7 calendar days. On that basis one engineer would spend 0.5 calendar days on this work; Blitzy ties up none of your engineers and took 0.1 calendar days. An engineer working with an AI coding assistant is held for the whole of the work, because they start it, steer it and check what comes back; with Blitzy your team approves the plan beforehand and reviews the pull request afterwards, and is free for other work in between. The time your team spends approving the plan and reviewing the pull request is not counted in this report.
- **Run time — 1 hour.** Blitzy's run time counts each clock hour in which the run was working and leaves out the hours it waited. It works around the clock, so 24 of those hours are one calendar day.
- **Lines — 1.** The lines this delivery is billed for at commit `c8732c477e28ffbcbf44e886f48b1a7b1b463e0f`. Code, comments and removed lines are billed; blank lines are not. The bill also charges the current Project Guide and the current Value Report once each, and those lines are not in this report's figures.
