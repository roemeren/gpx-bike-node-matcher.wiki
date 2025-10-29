# ⚙️ Background Threading and Cooperative Cancellation

This page explains why the app uses a **background thread** and an **event object** to handle processing, and how these two elements make the Dash interface stay responsive — even while heavy geospatial work is being done in the background.

---

## 🧭 Why We Need a Background Thread

When a user uploads a GPX ZIP file and starts processing, the app launches a large, mostly sequential workflow that:

- Unzips GPX files  
- Parses and buffers geometries  
- Matches them to the bike node network  
- Generates summary files, tables and GeoJSON objects

Each step can take several seconds or minutes, and some loops (e.g. iterating over each GPX file) are long-running.  
If we were to run all of this inside the main Dash callback, the UI would **freeze completely** until processing finished — no updates, no progress bar, and no Cancel button.

To avoid that, we *offload* the heavy computation to a **background thread**.  
The Dash app (main thread) immediately regains control and can keep doing other things:

- Updating the progress bar every few seconds  
- Showing which file is currently being processed  
- Letting the user click *Cancel* if needed  

In short:  
> The background thread does the work, while the main thread handles the interface.

---

## 🔄 How the Thread Communicates with the App

The two threads share a simple dictionary called `progress_data`, which stores:

- Current step name (`current-task`)  
- Progress percentage (`progress`)  
- Status (`running`, `finished`, `cancelled`, etc.)  

The main thread checks (`polls`) this dictionary every few seconds via a Dash `dcc.Interval` component (the *progress poller*).  
Each poll updates the UI accordingly — progress bar, messages, and button states.

This way, the app never blocks or waits directly on the worker thread; it just looks at shared state that both threads can safely read or write.

---

## 🛑 Why We Also Need an Event Object

While the background thread is running, we need a safe way to **stop it early** when the user clicks *Cancel*.  
Python threads can’t be forcefully terminated, so the only reliable solution is **cooperative cancellation**.

To achieve this, the app uses a `threading.Event` object called `_stop_event`, which acts as a shared signal between the main thread and the worker:

1. When the user clicks *Cancel*, the main thread sets the event:  
   ```python
   _stop_event.set()
   ```
2. Inside the processing routine, the worker checks this flag at safe points:
   ```python
   if stop_event.is_set():
       # stop gracefully after current step
       return
    ```
3. When the worker returns "Cancelled", the main Dash callback detects it,
updates the UI with “Processing cancelled for <filename>”,
re-enables the buttons, and stops the polling loop — ending the process cleanly.

This pattern ensures that both threads cooperate to stop safely, rather than one being interrupted mid-execution.

## 🧩 Putting It All Together

Here’s how it flows in practice:

1. The user uploads a ZIP and clicks Process
→ Main thread starts a background thread running `process_gpx_zip()`
2. The main thread immediately enables the poller
→ Progress updates appear in the UI every 2 seconds
3. If the user clicks Cancel, the main thread sets `_stop_event`
→ The background thread notices it at the next safe check
4. The worker cleans up and writes status = "cancelled"
→ The UI shows “Processing cancelled” and re-enables the buttons

This pattern keeps the app responsive and predictable even during long jobs, 
essential for apps like this one where processing can take minutes per dataset.

## 🧠 Summary

| Concept | Purpose |
|----------|----------|
| **Background thread** | Runs heavy processing without blocking the Dash UI |
| **Shared `progress_data`** | Communicates progress, messages, and status |
| **`_stop_event`** | Allows safe, cooperative cancellation of the worker |
| **Dash poller (`dcc.Interval`)** | Periodically refreshes UI with latest progress |

Together, these components form a **lightweight concurrency layer** within the Dash app —  
simple, reliable, and sufficient for running large geospatial workflows interactively.