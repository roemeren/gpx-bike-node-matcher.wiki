# ⚙️ Background Processing and Multi-User Handling

This page explains why the app uses a **background thread** and an **event object**. Together, they keep the Dash interface responsive while heavy geospatial work runs in the background. 

With recent updates, the same mechanism now also supports **multiple concurrent users**, each running their own background job independently.

> ⚠️ **Note**: Multi-user handling in this app is **designed for convenience and testing**. It does **not** include authentication or strict data isolation, so it should not be used for sensitive or private data in a shared environment.

---

## 🧭 Why We Need a Background Thread

When a user uploads a GPX ZIP file and starts processing, the app launches a large, mostly sequential workflow that:

- Unzips GPX files  
- Parses and buffers geometries  
- Matches them to the bike node network  
- Generates summary files, tables and GeoJSON objects

Each step can take several seconds or minutes, and some loops (e.g. iterating over each GPX file) are long-running.  
If all this ran inside the main Dash callback, the UI would freeze until processing finished.
There would be no updates, no progress bar, and no way to stop or interrupt the task.

To avoid that, we *offload* the heavy computation to a **background thread**.  
The Dash app (main thread) immediately regains control and can keep doing other things:

- Updating the progress bar every few seconds  
- Showing which file is currently being processed  
- Letting the user click *Cancel* if needed  

In short:  
> The background thread does the work, while the main thread handles the interface.

---

## 👥 Multi-User Extension

Originally, the app was designed for a single user at a time. Now, each connected user (or browser tab) gets a **unique session ID**, and the background processing is isolated per session.

Instead of using one global thread and one global progress dictionary, the app now keeps:

- a **dictionary of threads**, e.g. `_processing_threads[user_id]`,
- a **dictionary of stop events**, e.g. `_stop_events[user_id]`, and
- a **dictionary of progress states**, e.g. `progress_data[user_id]`.

This structure allows multiple users to run their own workflows independently without overwriting each other’s state or progress.
Each user session has its own upload folder, progress tracker, and cancellation logic.

## 🔄 How the Thread Communicates with the App

The two threads share a simple dictionary called `progress_state`, which stores:

- Current step name (`current-task`)  
- Progress percentage (`progress`)  
- Status (`running`, `finished`, `cancelled`, etc.) 

In the multi-user version, this dictionary is nested per session: `progress_data[user_id]['progress']`, `progress_data[user_id]['status']`, etc.

The main thread checks each user’s dictionary every few seconds using a Dash `dcc.Interval` component.
Each poll updates the UI with the latest progress, messages, and button states — without ever blocking or interfering with other users’ jobs.

---

## 🛑 Why We Also Need an Event Object

While the background thread is running, we need a safe way to **stop it early** when the user clicks *Cancel*.  Python threads can’t be forcefully terminated, so the only reliable solution is **cooperative cancellation**.

To achieve this, the app uses a `threading.Event` object called `_stop_event`, which acts as a shared signal between the main thread and the worker:

1. When the user clicks *Cancel*, the main thread sets the event:  
   ```python
   _stop_events[user_id].set()
   ```
2. Inside the processing routine (called with `stop_event=_stop_events[user_id]`), the worker checks this flag at safe points:
   ```python
   if stop_event.is_set():
       # stop gracefully after current step
       return
   ```
3. When the worker returns "Cancelled", the main Dash callback updates the UI and stops polling for that session only.

This pattern ensures that multiple background jobs can stop safely and independently.

## 🧩 Putting It All Together

Here’s how it flows in practice:

1. The user uploads a ZIP and clicks **Process** → Main thread starts a background thread running `process_gpx_zip()`
2. The main thread immediately enables the **poller** → Progress updates appear in the UI every 2 seconds
3. If the user clicks Cancel, the main thread sets `_stop_events[user_id]` → The background thread notices it at the next safe check
4. The worker cleans up and writes `progress_data[user_id]["status"] = "cancelled"` → The UI shows “Processing cancelled” and re-enables the buttons

This pattern keeps the app responsive and predictable even during long jobs, 
essential for apps like this one where processing can take minutes per dataset.

## 🧠 Summary

| Concept | Purpose |
|----------|----------|
| **Background thread** | Runs heavy processing without blocking the Dash UI |
| **Per-user thread & event dictionaries** | Isolate concurrent users and prevent shared state conflicts |
| **Shared `progress_data[user_id]`** | Communicates progress, messages, and status per session |
| **Stop event** | Enables safe, cooperative cancellation |
| **Dash poller (`dcc.Interval`)** | Periodically refreshes the UI with per-user progress |

Together, these components form a lightweight concurrency layer that is both **interactive and multi-user aware**, suitable for long-running geospatial workflows.