# Hugo GitHub Calendar Parts

A Hugo partial template that displays a GitHub-like activity calendar. It visualizes posting activity over the past 365 days and allows users to click on dates to view the list of posts from that day.

## Features

- 📅 Visualize posting activity over the last 365 days
- 🎨 GitHub-style green color scheme
- 🌓 Dark mode support
- 📱 Responsive design
- 🖱️ Clickable date cells to display post lists
- ⚡ All-in-one design with JavaScript and CSS included

![img](assets/hugo-github-cal-parts.png)

## Preview

The calendar displays activity levels as follows:

- No posts: Light gray
- 1 post: Light green
- 2 posts: Medium green
- 3 posts: Dark green
- 4+ posts: Darkest green

## Installation

### 1. Place the File

Place `activity-calendar.html` in your project's `layouts/partials/calendar/` directory.

```
your-hugo-site/
└── layouts/
    └── partials/
        └── calendar/
            └── activity-calendar.html
```

### 2. Add to Template

Add the following code where you want to display the calendar (e.g., `layouts/_default/baseof.html`, `layouts/index.html`, etc.):

```go
{{ partial "calendar/activity-calendar.html" . }}
```

## Configuration

### Calendar Target Sections

By default, the calendar aggregates posts from sections specified in `mainSections` in your `config.toml` (or `config.yaml`).

To specify dedicated sections for the calendar, configure as follows:

```toml
# config.toml
[params]
  calendarSections = ["posts", "blog", "articles"]
```

```yaml
# config.yaml
params:
  calendarSections:
    - posts
    - blog
    - articles
```

## Usage Examples

### Display in Sidebar

```go
<!-- layouts/partials/sidebar.html -->
<aside class="sidebar">
  {{ partial "calendar/activity-calendar.html" . }}
</aside>
```

### Display on Home Page

```go
<!-- layouts/index.html -->
{{ define "main" }}
  <div class="home-content">
    {{ partial "calendar/activity-calendar.html" . }}
    
    <h2>Recent Posts</h2>
    {{ range first 10 .Site.RegularPages }}
      <!-- Post list -->
    {{ end }}
  </div>
{{ end }}
```

## Customization

### Color Scheme

To change the color scheme, edit the CSS section in `activity-calendar.html`:

```css
/* Light mode */
.calendar-day.level-0 { background-color: #ebedf0; }
.calendar-day.level-1 { background-color: #9be9a8; }
.calendar-day.level-2 { background-color: #40c463; }
.calendar-day.level-3 { background-color: #30a14e; }
.calendar-day.level-4 { background-color: #216e39; }

/* Dark mode */
@media (prefers-color-scheme: dark) {
  .calendar-day.level-0 { background-color: #161b22; }
  .calendar-day.level-1 { background-color: #0e4429; }
  .calendar-day.level-2 { background-color: #006d32; }
  .calendar-day.level-3 { background-color: #26a641; }
  .calendar-day.level-4 { background-color: #39d353; }
}
```

### Changing the Title

To change the calendar title, edit the following line:

```html
<h3 class="calendar-title">Post Activity (Last 365 Days)</h3>
```

### Adjusting Cell Size

To change the cell size, adjust the following CSS properties:

```css
.calendar-grid {
  grid-template-rows: repeat(7, 12px); /* Cell height */
  grid-auto-columns: 12px;             /* Cell width */
  gap: 3px;                            /* Gap between cells */
}

.calendar-day {
  width: 12px;
  height: 12px;
}
```

### Changing the Display Period

To display a different period instead of the last 365 days:

```go
{{- $startDate := $endDate.AddDate 0 0 -364 -}}  {{/* Change -364 */}}
{{- $totalDays := 365 -}}  {{/* Change 365 */}}
```

## How It Works

1. **Data Aggregation**: Uses Hugo's template functionality to aggregate posts from the past 365 days by date
2. **Grid Generation**: Generates a grid layout of 7 rows × ~53 columns for 365 days of cells
3. **Interactive**: JavaScript handles click events on date cells to display the post list

## License

MIT

## References

- [GitHub Contribution Graph](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/managing-contribution-graphs-on-your-profile/viewing-contributions-on-your-profile)
- [Hugo Partial Templates](https://gohugo.io/templates/partials/)
