My Pomodoro is the best, just a couple of small libraries and a simple cli alias to start.

```
# Mac setup for pomo
work() {
  echo "starting work"
  say "starting  work"
  timer 60m && terminal-notifier -message 'Pomodoro' -title "Work Timer is up! Take a break." -sound Crystal -appIcon '~/Pictures/pom.png'\ && say "Take a break"
}

rest() {
  echo "break time"
  say "break time, get up for a few minutes."
  timer 15m && terminal-notifier -message 'Pomodoro' -title "Break finished" -sound Crystal -appIcon '~/Pictures/pom.png'\ && say "Time to get back to work"
}
        
```
