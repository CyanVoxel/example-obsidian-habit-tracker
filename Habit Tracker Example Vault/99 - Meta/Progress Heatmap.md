---
cssclasses:
  - wide
obsidianUIMode: live
obsidianEditingMode: source
---
### All Progress
```base
views:
  - type: heatmap-calendar
    name: All Tasks Heatmap
    filters:
      and:
        - worktime > 0
        - "!project.isEmpty()"
    order:
      - file.name
    imageProperty: note.Image
    dateProperty: file.name
    trackProperty: worktime
    showDayLabels: true
    showYearLabels: false
    showLegend: false
    shape: rounded
    reverseColors: false
    colorScheme: primary
    viewMode: week-grid
    customColors: "#050512, #7D6FBB"
    trackType: number
    minValue: 0
    maxValue: 10

```
### Writing
```base
views:
  - type: heatmap-calendar
    name: Writing Heatmap
    filters:
      and:
        - project.contains(link("WritingHabit"))
        - worktime > 0
    order:
      - file.name
    imageProperty: note.Image
    dateProperty: file.name
    trackProperty: worktime
    showDayLabels: true
    showYearLabels: false
    showLegend: false
    shape: rounded
    reverseColors: false
    colorScheme: primary
    viewMode: week-grid
    customColors: "#050512, #e22c3c"
    trackType: number
    minValue: 0
    maxValue: 10

```
### Passion Project
```base
views:
  - type: heatmap-calendar
    name: Passion Project Heatmap
    filters:
      and:
        - project.contains(link("PassionProject"))
        - worktime > 0
    order:
      - file.name
    imageProperty: note.Image
    dateProperty: file.name
    trackProperty: worktime
    showDayLabels: true
    showYearLabels: false
    showLegend: false
    shape: rounded
    reverseColors: false
    colorScheme: primary
    viewMode: week-grid
    customColors: "#050512, #52eea3"
    trackType: number
    minValue: 0
    maxValue: 10

```
