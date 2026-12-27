---
title: "JsPsych"
date: 2026-06-01T21:20:46+08:00
draft: false
---



## 1. Creating an Experiment: The Timeline

On my computer, jsPsych is used with **npm + Vite**, not with CDN scripts.

This means:

```js
type: jsPsychHtmlKeyboardResponse
```

should be written as:

```js
type: htmlKeyboardResponse
```

And the plugins are imported at the top of the JavaScript file.

A typical JavaScript file begins like this:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";
```

The experiment is loaded from `index.html` like this:

```html
<script type="module" src="./timeline_overview.js"></script>
```

---

### A Single Trial

A trial is an object describing one step in the experiment. The most important feature is the `type` parameter, which tells jsPsych which plugin to use.

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const trial = {
    type: htmlKeyboardResponse,
    stimulus: "Welcome to the experiment."
};

jsPsych.run([trial]);
```

In this setup:

```js
type: htmlKeyboardResponse
```

means that this trial uses the `html-keyboard-response` plugin.

---

### Multiple Trials

To create multiple trials, create each trial object and push it into the timeline array.

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const timeline = [];

const trial_1 = {
    type: htmlKeyboardResponse,
    stimulus: "This is trial 1."
};
timeline.push(trial_1);

const trial_2 = {
    type: htmlKeyboardResponse,
    stimulus: "This is trial 2."
};
timeline.push(trial_2);

const trial_3 = {
    type: htmlKeyboardResponse,
    stimulus: "This is trial 3."
};
timeline.push(trial_3);

jsPsych.run(timeline);
```

The order of `timeline.push()` determines the order of the experiment:

```text
trial_1 → trial_2 → trial_3
```

---

### Nested Timelines

Each object on the timeline can also have its own timeline.

This is useful when several trials share the same plugin and the same general parameters.

```js
import { initJsPsych } from "jspsych";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const judgment_trials = {
    type: imageKeyboardResponse,
    prompt: "<p>Press a number 1-7 to indicate how unusual the image is.</p>",
    choices: ["1", "2", "3", "4", "5", "6", "7"],
    timeline: [
        { stimulus: "img/image1.png" },
        { stimulus: "img/image2.png" },
        { stimulus: "img/image3.png" }
    ]
};

jsPsych.run([judgment_trials]);
```

Here, all three trials share:

```js
type: imageKeyboardResponse
prompt: ...
choices: ...
```

Only the image changes.

You can also override a parameter inside the nested timeline:

```js
const judgment_trials = {
    type: imageKeyboardResponse,
    prompt: "<p>Press a number 1-7 to indicate how unusual the image is.</p>",
    choices: ["1", "2", "3", "4", "5", "6", "7"],
    timeline: [
        { stimulus: "img/image1.png" },
        { stimulus: "img/image2.png", prompt: "<p>Press 1 for this trial.</p>" },
        { stimulus: "img/image3.png" }
    ]
};
```

The second trial uses a different prompt.

---

### Timeline Variables

Timeline variables are useful when the same procedure is repeated with different stimuli.

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const face_name_procedure = {
    timeline: [
        {
            type: htmlKeyboardResponse,
            stimulus: "+",
            choices: "NO_KEYS",
            trial_duration: 500
        },
        {
            type: imageKeyboardResponse,
            stimulus: jsPsych.timelineVariable("face"),
            choices: "NO_KEYS",
            trial_duration: 2500
        }
    ],
    timeline_variables: [
        { face: "img/person-1.jpg" },
        { face: "img/person-2.jpg" },
        { face: "img/person-3.jpg" },
        { face: "img/person-4.jpg" }
    ]
};

jsPsych.run([face_name_procedure]);
```

This produces:

```text
fixation → person-1
fixation → person-2
fixation → person-3
fixation → person-4
```

The value is accessed with:

```js
jsPsych.timelineVariable("face")
```

---

### Timeline Variables with More Than One Variable

You can include several variables for each stimulus.

```js
const face_name_procedure = {
    timeline: [
        {
            type: htmlKeyboardResponse,
            stimulus: "+",
            choices: "NO_KEYS",
            trial_duration: 500
        },
        {
            type: htmlKeyboardResponse,
            stimulus: jsPsych.timelineVariable("name"),
            trial_duration: 1000,
            choices: "NO_KEYS"
        },
        {
            type: imageKeyboardResponse,
            stimulus: jsPsych.timelineVariable("face"),
            choices: "NO_KEYS",
            trial_duration: 1000
        }
    ],
    timeline_variables: [
        { face: "img/person-1.jpg", name: "Alex" },
        { face: "img/person-2.jpg", name: "Beth" },
        { face: "img/person-3.jpg", name: "Chad" },
        { face: "img/person-4.jpg", name: "Dave" }
    ]
};
```

Each timeline variable object now contains:

```js
face
name
```

---

### Dynamic Parameters

A parameter can also be a function.

This is useful when you want to combine timeline variables into one display.

```js
const face_name_procedure = {
    timeline: [
        {
            type: htmlKeyboardResponse,
            stimulus: "+",
            choices: "NO_KEYS",
            trial_duration: 500
        },
        {
            type: htmlKeyboardResponse,
            stimulus: jsPsych.timelineVariable("name"),
            trial_duration: 1000,
            choices: "NO_KEYS"
        },
        {
            type: htmlKeyboardResponse,
            stimulus: function () {
                const html = `
                    <img src="${jsPsych.timelineVariable("face")}">
                    <p>${jsPsych.timelineVariable("name")}</p>
                `;
                return html;
            },
            choices: "NO_KEYS",
            trial_duration: 2500
        }
    ],
    timeline_variables: [
        { face: "img/person-1.jpg", name: "Alex" },
        { face: "img/person-2.jpg", name: "Beth" },
        { face: "img/person-3.jpg", name: "Chad" },
        { face: "img/person-4.jpg", name: "Dave" }
    ]
};
```

Here, the stimulus is created dynamically from both:

```js
jsPsych.timelineVariable("face")
jsPsych.timelineVariable("name")
```

---

### Random Orders of Trials

To randomize the order of timeline variables, add:

```js
randomize_order: true
```

Example:

```js
const face_name_procedure = {
    timeline: [
        {
            type: htmlKeyboardResponse,
            stimulus: "+",
            choices: "NO_KEYS",
            trial_duration: 500
        },
        {
            type: imageKeyboardResponse,
            stimulus: jsPsych.timelineVariable("face"),
            choices: "NO_KEYS",
            trial_duration: 2500
        }
    ],
    timeline_variables: [
        { face: "img/person-1.jpg" },
        { face: "img/person-2.jpg" },
        { face: "img/person-3.jpg" },
        { face: "img/person-4.jpg" }
    ],
    randomize_order: true
};
```

Now the order of the four faces is randomized.

---

### Sampling Methods

Sampling methods control how timeline variables are selected.

#### With Replacement

```js
sample: {
    type: "with-replacement",
    size: 10
}
```

This samples 10 trials. The same item can appear more than once.

#### With Unequal Probabilities

```js
sample: {
    type: "with-replacement",
    size: 10,
    weights: [3, 1, 1, 1]
}
```

The first item is three times more likely to be selected than the others.

#### Without Replacement

```js
sample: {
    type: "without-replacement",
    size: 3
}
```

This randomly selects 3 items from the timeline variables.

#### Fixed Repetitions

```js
sample: {
    type: "fixed-repetitions",
    size: 3
}
```

Each item appears 3 times, in a randomized order.

#### Alternating Groups

```js
sample: {
    type: "alternate-groups",
    groups: [[0, 2], [1, 3]],
    randomize_group_order: false
}
```

This alternates between two groups.

#### Custom Sampling Function

```js
sample: {
    type: "custom",
    fn: function (t) {
        return t.reverse();
    }
}
```

This reverses the order of the timeline variables.

---

### Repeating a Timeline

You can repeat a timeline with `repetitions`.

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const trial = {
    type: htmlKeyboardResponse,
    stimulus: "This trial will be repeated twice."
};

const node = {
    timeline: [trial],
    repetitions: 2
};

jsPsych.run([node]);
```

This runs the same trial twice.

---

### Repetitions with Timeline Variables

You can combine `repetitions` with `timeline_variables`.

```js
const face_name_procedure = {
    timeline: [
        {
            type: imageKeyboardResponse,
            stimulus: jsPsych.timelineVariable("face"),
            choices: "NO_KEYS",
            trial_duration: 1000
        }
    ],
    timeline_variables: [
        { face: "img/person-1.jpg" },
        { face: "img/person-2.jpg" },
        { face: "img/person-3.jpg" },
        { face: "img/person-4.jpg" }
    ],
    randomize_order: true,
    repetitions: 3
};
```

This shows each face 3 times.

If `randomize_order` is `true`, the order is randomized before each repetition.

---

### Looping Timelines

A timeline can repeat depending on the participant’s response.

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const trial = {
    type: htmlKeyboardResponse,
    stimulus: "This trial is in a loop. Press R to repeat this trial, or C to continue.",
    choices: ["r", "c"]
};

const loop_node = {
    timeline: [trial],
    loop_function: function (data) {
        if (jsPsych.pluginAPI.compareKeys(data.values()[0].response, "r")) {
            return true;
        } else {
            return false;
        }
    }
};

jsPsych.run([loop_node]);
```

The timeline repeats if the participant presses `R`.

It ends if the participant presses `C`.

---

### Conditional Timelines

A timeline can be skipped depending on a previous response.

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const pre_if_trial = {
    type: htmlKeyboardResponse,
    stimulus: "The next trial is conditional. Press S to skip it, or V to view it.",
    choices: ["s", "v"]
};

const if_trial = {
    type: htmlKeyboardResponse,
    stimulus: "You chose to view the trial. Press any key to continue."
};

const if_node = {
    timeline: [if_trial],
    conditional_function: function () {
        const data = jsPsych.data.get().last(1).values()[0];

        if (jsPsych.pluginAPI.compareKeys(data.response, "s")) {
            return false;
        } else {
            return true;
        }
    }
};

const after_if_trial = {
    type: htmlKeyboardResponse,
    stimulus: "This is the trial after the conditional."
};

jsPsych.run([pre_if_trial, if_node, after_if_trial]);
```

If the participant presses `S`, the conditional trial is skipped.

If the participant presses `V`, the conditional trial is shown.

---

### Timeline Callbacks

You can run functions at the start or end of a timeline node.

```js
const procedure = {
    timeline: [trial_1, trial_2],
    on_timeline_start: function () {
        console.log("The trial procedure just started.");
    },
    on_timeline_finish: function () {
        console.log("The trial procedure just finished.");
    }
};
```

This also works with timeline variables.

```js
const face_name_procedure = {
    timeline: [
        {
            type: imageKeyboardResponse,
            stimulus: jsPsych.timelineVariable("face"),
            choices: "NO_KEYS",
            trial_duration: 1000
        }
    ],
    timeline_variables: [
        { face: "img/person-1.jpg", name: "Alex" },
        { face: "img/person-2.jpg", name: "Beth" },
        { face: "img/person-3.jpg", name: "Chad" },
        { face: "img/person-4.jpg", name: "Dave" }
    ],
    randomize_order: true,
    on_timeline_start: function () {
        console.log("First trial is starting.");
    },
    on_timeline_finish: function () {
        console.log("Last trial just finished.");
    }
};
```

When `repetitions` is greater than 1, these functions run once per repetition.

```js
let repetition_count = 0;

const procedure = {
    timeline: [trial_1, trial_2],
    repetitions: 3,
    on_timeline_start: function () {
        repetition_count++;
        console.log("Repetition number ", repetition_count, " has just started.");
    },
    on_timeline_finish: function () {
        console.log("Repetition number ", repetition_count, " has just finished.");
    }
};
```

---

### Summary


The overall structure is:

```text
index.html
↓
loads timeline_overview.js
↓
imports jsPsych and plugins
↓
creates timeline
↓
pushes trials or procedures
↓
runs jsPsych.run(timeline)
```


---




## 2. Plugins in jsPsych

In jsPsych, **plugins** define the kinds of trials or events that occur during an experiment.  

- General plugins: display instructions, images, or play sounds while collecting responses.  
- Specific plugins: implement tasks like visual search, the Implicit Association Test, or other specialized procedures.  

Plugins provide a structure for a trial, but allow customization and flexibility.  

For example, the `image-keyboard-response` plugin shows an image and collects a keyboard response. You can specify:

- The stimulus
- Allowed keys
- Stimulus duration
- Response duration

Many options have default values; often you only need to specify the stimulus.

---

### Using a Plugin

To use a plugin in an **npm + Vite setup**:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();
```

- All trials require a `type` parameter that points to the plugin class (not a string).  
- Examples:

| Plugin name               | Trial `type`                     |
|----------------------------|---------------------------------|
| image-keyboard-response    | `imageKeyboardResponse`         |
| fullscreen                 | `fullscreen`                    |
| webgazer-init-camera       | `webgazerInitCamera`            |

#### Defining a Simple Image Trial

```js
const image_trial = {
    type: imageKeyboardResponse,
    stimulus: 'images/happy_face.jpg'
}
```

#### Overriding Defaults

```js
const image_trial = {
  type: imageKeyboardResponse,
  stimulus: 'images/happy_face.jpg',
  trial_duration: 3000,
  post_trial_gap: 2000
}
```

---

### Common Plugin Parameters

All plugins accept a variety of parameters. Some universal parameters include:

| Parameter                | Type               | Default       | Description |
|---------------------------|------------------|---------------|-------------|
| data                      | object            | undefined     | Additional properties to store for the trial. |
| post_trial_gap            | numeric           | null          | Time in ms between this trial and the next. |
| on_start                  | function          | `function(){}`| Called at the start of a trial; receives editable trial parameters. |
| on_finish                 | function          | `function(){}`| Called at the end of a trial; receives trial data. |
| on_load                   | function          | `function(){}`| Called after the trial has loaded but before user interactions. |
| css_classes               | string/array      | null          | Add CSS classes to the trial element for custom styling. |
| save_trial_parameters     | object            | {}            | Specifies which trial parameters are saved to data. |
| save_timeline_variables   | boolean/array     | false         | Determines whether timeline variables are saved. |
| record_data               | boolean           | true          | Determines if trial data is recorded. |

---

### Data Parameter Example

The `data` parameter can store trial-specific information:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: '<<<<<',
  choices: ['f','j'],
  data: {
    stimulus_type: 'congruent',
    target_direction: 'left'
  }
}
```

This allows easy aggregation by `stimulus_type` or `target_direction`.

---

### Post-Trial Gap (ITI)

The **inter-trial interval (ITI)** defaults to 0 ms.  
You can override it per trial:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: 'This trial has a 1.5s blank screen after.',
  post_trial_gap: 1500
}
```

---

### on_start Parameter

`on_start` executes immediately before a trial runs:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: '<<<<<',
  choices: ['f','j'],
  data: {
    stimulus_type: 'congruent',
    target_direction: 'left'
  },
  on_start: function(trial){
    trial.stimulus = '<<><<';
    trial.data.stimulus_type = 'incongruent';
    trial.data.target_direction = 'right';
  }
}
```

The **`on_start` parameter** is a **callback function** that executes **immediately before the trial begins**, after it has been initialized but **before it is displayed to the participant**.



#### How `on_start` Works

- Receives a single argument, `trial`, which is an **editable copy of the trial object**.
- Allows you to **dynamically modify trial parameters** before the trial runs.
- Can modify:
  - `trial.stimulus` — the content shown to participants
  - `trial.data` — metadata or labels associated with the trial
  - Any other trial properties


#### Example in This Trial

- Original stimulus: `'<<<<<'`  
- Original data:  
  ```js
  {
    stimulus_type: 'congruent',
    target_direction: 'left'
  }
  ```
- `on_start` changes the trial to:  
  - `trial.stimulus` → `'<<><<'` (central arrow is now incongruent)  
  - `trial.data.stimulus_type` → `'incongruent'`  
  - `trial.data.target_direction` → `'right'`  

> Effectively, the trial is dynamically transformed **right before it is presented**.



#### Summary

- **Purpose:** Dynamically update trial parameters just before the trial runs.  
- **Timing:** Executes immediately before rendering the trial on screen.  
- **Common Use Cases:**  
  - Randomizing trial conditions  
  - Adapting stimuli based on previous responses  
  - Modifying trial metadata in `data`  
  - Adjusting task difficulty dynamically  

> Note: `on_start` differs from `on_finish`, which runs **after** the trial ends, typically for computing new data properties or updating experiment state.



**More on `on_start` parameter**

In that simple example, there is **no real need** to change the stimulus from congruent to incongruent.

The example is mainly designed to show that `on_start` **can** change trial properties before the trial begins. But pedagogically, it is a little confusing because it looks as if we first define one trial and then deliberately replace it with another trial.

A clearer way to think about it is this:

```text
on_start is useful when the final version of the trial is not fully known until the moment the trial begins.
```

**In the example, what happens?**

The trial is first defined as:

```js
stimulus: '<<<<<',
data: {
  stimulus_type: 'congruent',
  target_direction: 'left'
}
```

But immediately before the trial starts, `on_start` changes it to:

```js
stimulus: '<<><<',
data: {
  stimulus_type: 'incongruent',
  target_direction: 'right'
}
```

So the participant never really sees the original `'<<<<<'` trial. They only see the modified version.

That means this example is not saying:

```text
You should normally define a congruent trial and then change it into an incongruent trial.
```

It is saying:

```text
on_start gives you one last chance to modify the trial before it appears.
```

**A better beginner version**

Without `on_start`, you would normally just write the incongruent trial directly:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: '<<><<',
  choices: ['f','j'],
  data: {
    stimulus_type: 'incongruent',
    target_direction: 'right'
  }
};
```

This is clearer and better for simple experiments.

So for beginner-level jsPsych, you usually **do not need `on_start`**.

**When is `on_start` actually useful?**

`on_start` is useful when the trial depends on something that happens earlier in the experiment.

For example, suppose you want to change the next trial depending on the participant’s previous answer.

```js
const adaptive_trial = {
  type: htmlKeyboardResponse,
  stimulus: 'Default stimulus',
  choices: ['f', 'j'],
  on_start: function(trial) {
    const last_trial = jsPsych.data.get().last(1).values()[0];

    if (last_trial.correct === true) {
      trial.stimulus = 'Now try a harder one: <<><<';
      trial.data = {
        difficulty: 'hard'
      };
    } else {
      trial.stimulus = 'Let us try an easier one: <<<<<';
      trial.data = {
        difficulty: 'easy'
      };
    }
  }
};
```

Here, `on_start` makes sense because the next trial cannot be fully decided until the previous trial is finished.

**Another useful case: randomizing a trial at the last moment**

Suppose you want a fixation duration to be randomly chosen just before the trial starts:

```js
const fixation = {
  type: htmlKeyboardResponse,
  stimulus: '+',
  choices: 'NO_KEYS',
  trial_duration: 1000,
  on_start: function(trial) {
    trial.trial_duration = jsPsych.randomization.sampleWithoutReplacement(
      [500, 750, 1000, 1250],
      1
    )[0];
  }
};
```

But even here, jsPsych often allows a simpler version:

```js
trial_duration: function() {
  return jsPsych.randomization.sampleWithoutReplacement(
    [500, 750, 1000, 1250],
    1
  )[0];
}
```

So `on_start` is not always necessary.

**Practical rule for you**

Use ordinary trial parameters first:

```js
stimulus: ...
choices: ...
data: ...
trial_duration: ...
```

Use `on_start` only when:

```text
The trial needs to be changed immediately before it starts.
```

For example:

```text
previous response affects the next stimulus
participant condition affects the next trial
trial difficulty changes adaptively
stimuli are selected dynamically
some data labels must be updated at the last moment
```

For the flanker example, a simpler and clearer version is:

```js
const congruent_left = {
  type: htmlKeyboardResponse,
  stimulus: '<<<<<',
  choices: ['f', 'j'],
  data: {
    stimulus_type: 'congruent',
    target_direction: 'left'
  }
};

const incongruent_right = {
  type: htmlKeyboardResponse,
  stimulus: '<<><<',
  choices: ['f', 'j'],
  data: {
    stimulus_type: 'incongruent',
    target_direction: 'right'
  }
};
```

That is what you should prefer at this learning stage.



---




### on_finish Parameter

`on_finish` executes after the trial ends:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: '<<<<<',
  choices: ['f','j'],
  data: {
    stimulus_type: 'congruent',
    target_direction: 'left',
    correct_response: 'f'
  },
  on_finish: function(data){
    data.correct = jsPsych.pluginAPI.compareKeys(data.response, data.correct_response);
  }
}
```

- Useful for calculating trial-specific values like correctness.


In this chunk:   

the **`on_finish` parameter** is a **callback function** that runs **immediately after the trial ends**—after the participant has responded (or the trial duration ends).

**How it works in this example**:

* `data` is the object representing all data collected for this trial, including the participant’s response.
* `jsPsych.pluginAPI.compareKeys(data.response, data.correct_response)` checks whether the participant pressed the correct key.
* The result (`true` or `false`) is stored as a new property in `data.correct`.

**Key points**:

1. **Purpose:** Allows you to **compute new values or update trial data** after the trial finishes.
2. **Timing:** Runs **after** the trial, unlike `on_start` which runs before it.
3. **Use cases:**
   * Compute correctness of a response (as in this example).
   * Add reaction-time-based calculations.
   * Update trial metadata dynamically.
   * Perform custom logging for the trial.

**Example after trial ends:**

If the participant pressed `'f'`:

```json
{
  "trial_type": "htmlKeyboardResponse",
  "stimulus": "<<<<<",
  "response": "f",
  "stimulus_type": "congruent",
  "target_direction": "left",
  "correct_response": "f",
  "correct": true
}
```

If they pressed `'j'`:

```json
{
  "trial_type": "htmlKeyboardResponse",
  "stimulus": "<<<<<",
  "response": "j",
  "stimulus_type": "congruent",
  "target_direction": "left",
  "correct_response": "f",
  "correct": false
}
```

In short: **`on_finish` is used to augment or modify the trial data based on what happened during the trial.**







---

### on_load Parameter

`on_load` executes after the trial has fully loaded:

```js
const trial = {
  type: imageKeyboardResponse,
  stimulus: 'imgA.png',
  on_load: function() {
    setTimeout(function(){
      document.querySelector('img').src = 'imgB.png';
    }, 500);
  }
}
```

In this chunk:

the **`on_load` parameter** is a **callback function** that runs **immediately after the trial has finished loading**, but **before any participant interaction or trial-timing events occur**.

**How it works in this example**:

1. The trial initially displays `'imgA.png'`.
2. When the trial finishes loading, the `on_load` function executes.
3. Inside the `on_load` function, a `setTimeout` is used to change the image source to `'imgB.png'` after 500 ms.
4. The participant will see `'imgA.png'` for the first 500 ms, then `'imgB.png'` appears while the trial is still running.

**Key points**:

* **Purpose:** Modify the display after the trial is loaded but **before the participant responds**.
* **Timing:** Runs **after rendering the trial**, but **before trial duration or user input events conclude**.
* **Use cases:**

  * Dynamically change visual elements mid-trial.
  * Animate or swap images or stimuli.
  * Apply CSS changes after the DOM element is available.
  * Initialize third-party widgets (like WebGazer or videos) once the trial element exists.

**Visual Example**:

|Time (ms) |	Display|   
|--------------|--------|
|0 → 500	|   imgA.png|   
|500 → end	| imgB.png|   


0–500 ms: 'imgA.png' is visible.   
After 500 ms: 'imgB.png' replaces 'imgA.png'.


So `on_load` is **mainly for visual adjustments or DOM manipulations that need the trial to be fully loaded**. It is different from `on_start` (before trial begins) and `on_finish` (after trial ends).



**DOM manipulation** means using JavaScript to change the content, structure, or style of a webpage after it has loaded.

DOM stands for **Document Object Model**. In simple terms, it is the browser’s internal representation of the HTML page.

For example, this HTML:

```html
<img src="imgA.png">
<p>Hello</p>
```

is represented by the browser as page elements that JavaScript can find and change.

In your jsPsych example:

```js
document.querySelector('img').src = 'imgB.png';
```

this line means:

```text
Find the first <img> element on the page
↓
Change its src attribute
↓
Show a different image
```

So this is a DOM manipulation because JavaScript directly changes an HTML element on the page.

Other examples:

```js
document.querySelector('p').textContent = "New text";
```

changes paragraph text.

```js
document.querySelector('img').style.width = "300px";
```

changes image size.

```js
document.querySelector('body').style.backgroundColor = "lightgray";
```

changes the page background color.

In jsPsych, you usually do **not** need direct DOM manipulation, because plugins handle most display changes for you. But `on_load` is useful when you want to adjust something after the trial’s HTML elements already exist on the page.




---

### css_classes Parameter

Allows adding CSS classes to a trial for custom styling:

```html
<style>
  .flanker-stimulus { font-size: 500%; }
  .fixation { font-size: 80px; }
</style>
```

```js
const fixation_trial = {
  type: htmlKeyboardResponse,
  choices: "NO_KEYS",
  stimulus: '+',
  css_classes: ['fixation']
};

const flanker_trial = {
  type: htmlKeyboardResponse,
  choices: ["ArrowLeft", "ArrowRight"],
  stimulus: '>>>>>',
  prompt: '<span id="prompt">Press the left or right arrow key.</span>',
  css_classes: ['flanker-stimulus']
};
```

The `css_classes` parameter in jsPsych allows you to **attach one or more CSS classes to the display element for a trial**, so you can style it using CSS rules.

**How it works**:

1. **Define CSS rules** in your HTML `<style>` block or a stylesheet:

```html
<style>
  .flanker-stimulus { font-size: 500%; color: red; }
  .fixation { font-size: 80px; text-align: center; }
</style>
```

2. **Assign the class to a trial** using `css_classes`:

```js
const fixation_trial = {
  type: htmlKeyboardResponse,
  choices: "NO_KEYS",
  stimulus: '+',
  css_classes: ['fixation']   // applies the "fixation" CSS rule
};

const flanker_trial = {
  type: htmlKeyboardResponse,
  choices: ["ArrowLeft", "ArrowRight"],
  stimulus: '>>>>>',
  prompt: '<span id="prompt">Press the left or right arrow key.</span>',
  css_classes: ['flanker-stimulus']  // applies the "flanker-stimulus" CSS rule
};
```

**Key Points**:

* You can add **multiple classes** by listing them in the array:

```js
css_classes: ['class1', 'class2']
```

* CSS classes allow you to **control appearance** of text, images, or trial containers **without modifying the plugin itself**.
* This is useful for:

  * Changing font size, color, or style
  * Adding spacing or alignment
  * Applying trial-specific visual formatting

**Visual Effect in the Example**:

* `fixation_trial` shows the `+` sign in large font (80px) and centered.
* `flanker_trial` shows the arrows in huge font (500%) and red (if you add `color: red`) while keeping the prompt styled separately.

In short: `css_classes` **links a trial to custom CSS**, giving you full control over how each trial looks on the screen.





---

### save_trial_parameters Parameter

Specifies which parameters are saved:

```js
const trial = {
  type: jsPsychHtmlButtonResponse,
  stimulus: '<p style="color: orange; font-size: 48px; font-weight: bold;">BLUE</p>',
  choices: function() { return jsPsych.randomization.shuffle(['Yes','No']); },
  post_trial_gap: function() { return jsPsych.randomization.sampleWithoutReplacement([200,300,400,500],1)[0]; },
  save_trial_parameters: {
    choices: true,
    post_trial_gap: true,
    stimulus: false
  }
}
```

> You cannot remove `trial_index` from the data.


In the example:

the **`save_trial_parameters`** parameter controls **which trial properties are saved to the experiment data**.

**How it works**:

* Each trial has many properties (e.g., `stimulus`, `choices`, `post_trial_gap`, etc.).
* By default, some plugins automatically save certain parameters to the data.
* `save_trial_parameters` allows you to **explicitly choose which properties to include** in the data.

**In this example**:

```js
save_trial_parameters: {
  choices: true,
  post_trial_gap: true,
  stimulus: false
}
```

* `choices: true` → the order of the buttons that were displayed will be saved in the data.
* `post_trial_gap: true` → the post-trial gap duration for this trial will be saved in the data.
* `stimulus: false` → the HTML for the stimulus (`"BLUE"`) will **not** be saved.

**Why this is useful**:

1. **Avoid clutter:** You might have dynamic or large stimuli (images, HTML content) that you don’t want to store in the data for every trial.
2. **Save only relevant parameters:** Focus analysis on variables that matter, such as which button order was shown, or randomized timing.
3. **Control storage of dynamic values:** If a parameter is generated by a function (like `choices` or `post_trial_gap` here), this ensures the **actual value used during the trial** is saved.

So in short:

> `save_trial_parameters` lets you **selectively save trial properties** to the experiment data, which is especially useful when properties are dynamically generated.




---

### Default Data Collected by Plugins

All plugins store:

| Name         | Type   | Value                                      |
|--------------|--------|--------------------------------------------|
| trial_type   | string | Plugin used to run the trial               |
| trial_index  | number | Index of the trial across the experiment   |
| time_elapsed | number | Milliseconds since the experiment started  |





---
 






## 3. Extensions in jsPsych

In jsPsych, **extensions** allow you to extend the functionality of plugins.

A plugin defines the basic structure of a trial. An extension adds extra abilities to that trial.

For example, a normal trial may:

```text
show a stimulus
↓
collect a keyboard response
↓
save response time
```

With an extension, the same trial may also:

```text
show a stimulus
↓
collect a keyboard response
↓
track gaze position
↓
save gaze data together with trial data
```

A common example is **eye tracking**. An eye-tracking extension can allow a trial to collect gaze data while the participant is viewing a stimulus.


### Plugin vs. Extension

A useful distinction is:

```text
Plugin = defines what kind of trial happens
Extension = adds extra functionality to that trial
```

For example:

```text
htmlKeyboardResponse plugin
=
show HTML and collect keyboard response

webgazer extension
=
also collect eye-tracking/gaze data during the trial
```

So extensions do not usually replace plugins. They work **together with plugins**.


### Important Note for My Computer Setup

On my computer, jsPsych is used with **npm + Vite**, not with CDN scripts.

This means that instead of loading extensions with HTML `<script>` tags, I usually install and import extensions using npm-style imports.

The CDN-style tutorial may show something like this:

```html
<script src="https://unpkg.com/jspsych@8.2.3"></script>
<script src="https://unpkg.com/@jspsych/extension-example@1.0.0"></script>
```

But in my setup, the general pattern is:

```js
import { initJsPsych } from "jspsych";
import extensionExample from "@jspsych/extension-example";
import "jspsych/css/jspsych.css";
```

The exact import name depends on the specific extension.


### Basic Structure of Using an Extension

Using an extension usually involves two steps:

```text
Step 1: Initialize the extension in initJsPsych()
Step 2: Enable the extension in the trial
```

The general structure is:

```js
const jsPsych = initJsPsych({
  extensions: [
    {
      type: extensionExample,
      params: {
        // extension-level settings
      }
    }
  ]
});
```

Then, inside a trial:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial uses an extension.",
  extensions: [
    {
      type: extensionExample,
      params: {
        // trial-level settings
      }
    }
  ]
};
```


### Step 1: Initialize the Extension

The extension is first registered when initializing jsPsych.

```js
const jsPsych = initJsPsych({
  extensions: [
    {
      type: extensionExample,
      params: {
        // configuration options for the extension
      }
    }
  ]
});
```

This tells jsPsych:

```text
This experiment may use this extension.
```

The `extensions` parameter inside `initJsPsych()` is an array because an experiment may use more than one extension.

For example:

```js
const jsPsych = initJsPsych({
  extensions: [
    {
      type: extensionExample,
      params: {}
    }
  ]
});
```


### Step 2: Enable the Extension During a Trial

Initializing an extension does not necessarily mean that every trial will use it.

To use the extension on a particular trial, add an `extensions` parameter to that trial:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial uses an extension.",
  extensions: [
    {
      type: extensionExample,
      params: {}
    }
  ]
};
```

This tells jsPsych:

```text
Use this extension during this trial.
```

This is useful because you may not want an extension active for every trial.

For example:

```text
Welcome screen
Instructions
Practice trial
Main trial with eye tracking
Debrief screen
```

Only the main trial may need the extension.


### A Minimal Example

The following example shows the basic structure. It is written for the npm + Vite setup.

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import extensionExample from "@jspsych/extension-example";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  extensions: [
    {
      type: extensionExample,
      params: {}
    }
  ],
  on_finish: function () {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial uses an extension.",
  extensions: [
    {
      type: extensionExample,
      params: {}
    }
  ]
};

timeline.push(trial);

jsPsych.run(timeline);
```

This example shows the two important places where the extension appears:

```js
extensions: [
  {
    type: extensionExample,
    params: {}
  }
]
```

First inside `initJsPsych()`.

Then inside the trial.



### Why Initialize and Enable Separately?

This may look repetitive at first.

But the two steps do different things.

```text
initJsPsych()
=
make the extension available for the experiment

trial extensions
=
use the extension on this specific trial
```

This gives you control over when the extension is active.

For example:

```js
const instruction_trial = {
  type: htmlKeyboardResponse,
  stimulus: "Read the instructions carefully."
};

const main_trial = {
  type: htmlKeyboardResponse,
  stimulus: "Look at this stimulus.",
  extensions: [
    {
      type: extensionExample,
      params: {}
    }
  ]
};
```

In this example:

```text
instruction_trial
=
does not use the extension

main_trial
=
uses the extension
```



### Extension Parameters

Extensions may have their own parameters.

These are written inside `params`.

```js
const jsPsych = initJsPsych({
  extensions: [
    {
      type: extensionExample,
      params: {
        option1: "value1",
        option2: "value2"
      }
    }
  ]
});
```

A trial can also provide extension-specific parameters:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Trial with extension settings.",
  extensions: [
    {
      type: extensionExample,
      params: {
        trial_option: "value"
      }
    }
  ]
};
```

The exact parameters depend on the extension.

So when using a real extension, check that extension’s documentation.



### Example: Eye-Tracking Logic

A common use case for extensions is eye tracking.

The general idea is:

```text
Plugin:
show a stimulus and collect a response

Extension:
collect gaze data while the trial is running
```

A conceptual example:

```js
const image_trial = {
  type: imageKeyboardResponse,
  stimulus: "img/scene.png",
  choices: ["f", "j"],
  extensions: [
    {
      type: webgazerExtension,
      params: {
        targets: ["#jspsych-image-keyboard-response-stimulus"]
      }
    }
  ]
};
```

This means:

```text
During this image trial,
also collect gaze-related data using the extension.
```

The exact code depends on the actual eye-tracking extension and its documentation.



### Data Collected by Extensions

Extensions can add extra information to the trial data.

Without an extension, a trial may collect:

```text
response
rt
stimulus
trial_type
trial_index
time_elapsed
```

With an extension, the trial data may also include things like:

```text
gaze position
mouse position
browser interaction
additional stimulus information
```

The exact data depends on the extension.

This is one of the main reasons to use extensions.

---

### Relationship Between Plugins, Trials, and Extensions

The relationship can be understood like this:

```text
jsPsych experiment
│
├── timeline
│   ├── trial
│   │   ├── plugin
│   │   └── optional extension
│   │
│   ├── trial
│   │   ├── plugin
│   │   └── optional extension
│   │
│   └── trial
│       └── plugin
```

A trial must have a plugin:

```js
type: htmlKeyboardResponse
```

A trial may also have an extension:

```js
extensions: [
  {
    type: extensionExample,
    params: {}
  }
]
```



### When Should I Use an Extension?

Use an extension when the plugin alone does not collect or display everything you need.

For example, use an extension when you want to:

```text
collect eye-tracking data
track mouse movement
monitor browser interaction
add extra information to trial data
extend the behavior of existing plugins
```

Do not use an extension if a plugin parameter already does what you need.

For example:

```text
Need to show text?
Use htmlKeyboardResponse.

Need to show image and collect keypress?
Use imageKeyboardResponse.

Need to add trial condition labels?
Use the data parameter.

Need to collect gaze data during a trial?
Use an extension.
```



### Common Beginner Confusion

A common confusion is to think:

```text
extension = another type of trial
```

But this is not quite right.

A better way to think is:

```text
plugin = the trial type
extension = extra capability added to the trial
```

So this is required:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Hello"
};
```

But this is optional:

```js
extensions: [
  {
    type: extensionExample,
    params: {}
  }
]
```



### Learning Strategy

At this stage, the most important thing is to understand the structure, not memorize extension-specific details.

Focus on these questions:

```text
1. What plugin runs the trial?
2. What extra function does the extension add?
3. Is the extension initialized in initJsPsych()?
4. Is the extension enabled in the trial?
5. What extra data does the extension collect?
```

For now, learn the pattern:

```js
const jsPsych = initJsPsych({
  extensions: [
    {
      type: extensionName,
      params: {}
    }
  ]
});
```

and:

```js
const trial = {
  type: pluginName,
  stimulus: "Some stimulus",
  extensions: [
    {
      type: extensionName,
      params: {}
    }
  ]
};
```

---

### Summary

In jsPsych:

```text
Plugins define trials.
Extensions add extra functionality to trials.
```

The basic workflow is:

```text
install/import extension
↓
initialize extension in initJsPsych()
↓
add extension to specific trials
↓
run the timeline
↓
extension data is added to trial data
```

For my npm + Vite setup, use import statements rather than CDN script tags:

```js
import { initJsPsych } from "jspsych";
import extensionExample from "@jspsych/extension-example";
```

The exact package name and import name depend on the specific extension.

---











## 4. Dynamic Parameters

In jsPsych, many trial parameters can be written either as fixed values or as functions.

A fixed parameter is known before the experiment starts:

```js
stimulus: "Correct!"
```

A dynamic parameter is calculated right before the trial starts:

```js
stimulus: function() {
  return "Correct!";
}
```

Dynamic parameters are useful when the content of a trial depends on something that happened earlier in the experiment.

For example, feedback cannot always be known in advance:

```text
participant response
↓
check whether response was correct
↓
show Correct or Wrong feedback
```

The tutorial explains that when a parameter is written as a function, jsPsych evaluates that function right before the trial starts and uses the returned value as the actual parameter value. 


### Basic Idea

A normal trial parameter has a fixed value:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Welcome to the experiment."
};
```

Here, the stimulus is already known:

```text
Welcome to the experiment.
```

A dynamic parameter uses a function:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: function() {
    return "Welcome to the experiment.";
  }
};
```

The function must return the value that jsPsych should use.

The important rule is:

```text
function runs before the trial starts
↓
return value becomes the actual parameter value
```


### Why Dynamic Parameters Are Useful

Dynamic parameters are useful when you do not know the final value of a parameter at the beginning of the experiment.

For example, you may want to:

- give feedback based on the previous response
- randomize a timing value
- save the current difficulty level
- show a question based on a previous answer
- combine several changing values into one stimulus

A simple way to understand this is:

```text
Fixed parameter
=
known in advance

Dynamic parameter
=
calculated during the experiment
```


### Important Note for My Computer Setup

On my computer, jsPsych is used with **npm + Vite**, not with CDN scripts.

So CDN-style plugin names should be replaced with imported plugin names.

For example, the tutorial may use:

```js
type: jsPsychHtmlKeyboardResponse
```

But in my setup, I should write:

```js
type: htmlKeyboardResponse
```

A typical JavaScript file begins like this:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import surveyText from "@jspsych/plugin-survey-text";
import "jspsych/css/jspsych.css";
```

The experiment is loaded from `index.html` like this:

```html
<script type="module" src="./dynamic_parameters.js"></script>
```

---

### Example 1: Providing Feedback

Suppose we have a simple Flanker Task trial.

The participant sees:

```text
<<<<<
```

They should press:

```text
f
```

The trial records whether the response was correct.

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "<<<<<",
  choices: ["f", "j"],
  data: {
    stimulus_type: "congruent",
    target_direction: "left"
  },
  on_finish: function(data) {
    if (jsPsych.pluginAPI.compareKeys(data.response, "f")) {
      data.correct = true;
    } else {
      data.correct = false;
    }
  }
};
```

The `on_finish` function runs after the participant responds.

It adds a new property to the data:

```js
data.correct
```

This value is either:

```js
true
```

or:

```js
false
```

---

### Feedback Trial with Dynamic Stimulus

The feedback trial depends on whether the previous trial was correct.

We cannot know the feedback text before the participant responds.

So the `stimulus` parameter should be dynamic:

```js
const feedback = {
  type: htmlKeyboardResponse,
  trial_duration: 1000,
  stimulus: function() {
    const last_trial_correct = jsPsych.data.get().last(1).values()[0].correct;

    if (last_trial_correct) {
      return "<p>Correct!</p>";
    } else {
      return "<p>Wrong.</p>";
    }
  }
};
```

This means:

```text
look at the previous trial
↓
check whether correct is true or false
↓
return the feedback text
```

Then add both trials to the timeline:

```js
const timeline = [];

timeline.push(trial);
timeline.push(feedback);

jsPsych.run(timeline);
```

The participant experiences:

```text
Flanker trial
↓
feedback based on response
```

---

### Complete Feedback Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "<<<<<",
  choices: ["f", "j"],
  data: {
    stimulus_type: "congruent",
    target_direction: "left"
  },
  on_finish: function(data) {
    if (jsPsych.pluginAPI.compareKeys(data.response, "f")) {
      data.correct = true;
    } else {
      data.correct = false;
    }
  }
};

const feedback = {
  type: htmlKeyboardResponse,
  trial_duration: 1000,
  stimulus: function() {
    const last_trial_correct = jsPsych.data.get().last(1).values()[0].correct;

    if (last_trial_correct) {
      return "<p>Correct!</p>";
    } else {
      return "<p>Wrong.</p>";
    }
  }
};

timeline.push(trial);
timeline.push(feedback);

jsPsych.run(timeline);
```

---

### Understanding the Feedback Example

The key part is:

```js
const last_trial_correct = jsPsych.data.get().last(1).values()[0].correct;
```

This means:

```text
get all data
↓
take the last trial
↓
convert it to a normal object
↓
read the correct value
```

Then:

```js
if (last_trial_correct) {
  return "<p>Correct!</p>";
} else {
  return "<p>Wrong.</p>";
}
```

This means:

```text
if the last trial was correct
↓
show Correct

otherwise
↓
show Wrong
```

The feedback stimulus is not fixed. It changes based on the previous response.

---

### Note on Keyboard Responses

For keyboard responses, jsPsych recommends:

```js
jsPsych.pluginAPI.compareKeys(data.response, data.correct_response)
```

or:

```js
jsPsych.pluginAPI.compareKeys(data.response, "f")
```

This is useful because keyboard responses may involve case sensitivity.

For other kinds of responses, such as button responses, direct comparison may be enough:

```js
data.correct = data.response === data.correct_response;
```

For example:

```js
if (data.response == 0) {
  data.correct = true;
} else {
  data.correct = false;
}
```

Or more simply:

```js
data.correct = data.response === data.correct_response;
```

---

### Example 2: Randomizing a Parameter Value

Dynamic parameters can also be used to randomize timing.

For example, suppose you want the inter-trial interval to vary randomly.

First define a function:

```js
const random_duration = function() {
  const rand_dur = jsPsych.randomization.sampleWithoutReplacement(
    [500, 600, 700, 800],
    1
  )[0];

  return rand_dur;
};
```

Then use the function as a parameter value:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "+",
  post_trial_gap: random_duration
};
```

Notice that we write:

```js
post_trial_gap: random_duration
```

not:

```js
post_trial_gap: random_duration()
```

This is important.

If we write:

```js
post_trial_gap: random_duration()
```

the function runs immediately when the experiment is created.

If we write:

```js
post_trial_gap: random_duration
```

jsPsych runs the function later, right before the trial starts.

---

### Complete Random Duration Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const random_duration = function() {
  const rand_dur = jsPsych.randomization.sampleWithoutReplacement(
    [500, 600, 700, 800],
    1
  )[0];

  return rand_dur;
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "+",
  choices: "NO_KEYS",
  trial_duration: 500,
  post_trial_gap: random_duration
};

jsPsych.run([trial]);
```

This means:

```text
show fixation cross
↓
after trial ends, show blank screen
↓
blank screen duration is randomly chosen
```

---

### Dynamic Parameters and Anonymous Functions

A dynamic parameter can use an anonymous function:

```js
post_trial_gap: function() {
  return jsPsych.randomization.sampleWithoutReplacement([500, 600, 700, 800], 1)[0];
}
```

It can also use a named function:

```js
const random_duration = function() {
  return jsPsych.randomization.sampleWithoutReplacement([500, 600, 700, 800], 1)[0];
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "+",
  post_trial_gap: random_duration
};
```

Both are valid.

The named function version is useful when the same logic is reused in many trials.

---

### Example 3: Storing Changing Variables in Data

The `data` parameter can also be dynamic.

This is useful when you want to save a value that changes during the experiment.

For example, suppose there is a global variable:

```js
let current_difficulty;
```

This value may change during an adaptive task.

You can save the current value to the trial data like this:

```js
const trial = {
  type: surveyText,
  questions: [
    {
      prompt: "Please enter your response."
    }
  ],
  data: function() {
    return {
      difficulty: current_difficulty
    };
  }
};
```

This means:

```text
right before the trial starts
↓
get the current value of current_difficulty
↓
save it to the trial data
```

---

### Dynamic and Static Data Together

You can also make only part of the `data` object dynamic.

```js
const trial = {
  type: surveyText,
  questions: [
    {
      prompt: "Please enter your response."
    }
  ],
  data: {
    difficulty: function() {
      return current_difficulty;
    },
    task_part: "recall",
    block_number: 1
  }
};
```

Here:

```js
difficulty
```

is dynamic.

But:

```js
task_part
block_number
```

are fixed.

This is useful when a trial has both changing and unchanging metadata.

---

### Example 4: Dynamic Nested Parameters

Some parameters are nested.

For example, in survey plugins, the `questions` parameter is often an array of question objects.

A normal `questions` parameter looks like this:

```js
questions: [
  {
    prompt: "What is your favorite city?",
    required: true,
    name: "fav_city"
  },
  {
    prompt: "What is your favorite fruit?",
    required: true,
    name: "fav_fruit"
  }
]
```

You can make the whole `questions` parameter dynamic:

```js
let subject_id;

const trial = {
  type: surveyText,
  questions: function() {
    const questions_array = [
      {
        prompt: "Hi " + subject_id + "! What's your favorite city?",
        required: true,
        name: "fav_city"
      },
      {
        prompt: "What is your favorite fruit?",
        required: true,
        name: "fav_fruit"
      }
    ];

    return questions_array;
  }
};
```

This means:

```text
right before the survey trial starts
↓
use the current subject_id
↓
generate the questions
```

---

### Dynamic Individual Nested Parameters

You can also make one part of a nested parameter dynamic.

For example, the first question prompt can depend on an earlier response:

```js
const follow_up_trial = {
  type: surveyText,
  questions: [
    {
      prompt: function() {
        const favorite_city =
          jsPsych.data.getLastTrialData().values()[0].response.fav_city;

        const text =
          "Earlier you said your favorite city is " +
          favorite_city +
          ". What do you like most about " +
          favorite_city +
          "?";

        return text;
      },
      required: true,
      rows: 40,
      columns: 10
    },
    {
      prompt: "What is your favorite fruit?",
      required: true,
      name: "fav_fruit"
    }
  ]
};
```

This means:

```text
get the previous answer
↓
insert it into the next question
↓
show a personalized follow-up question
```

---

### Example: First Survey and Follow-Up Survey

```js
import { initJsPsych } from "jspsych";
import surveyText from "@jspsych/plugin-survey-text";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const first_survey = {
  type: surveyText,
  questions: [
    {
      prompt: "What is your favorite city?",
      required: true,
      name: "fav_city"
    }
  ]
};

const follow_up_survey = {
  type: surveyText,
  questions: [
    {
      prompt: function() {
        const favorite_city =
          jsPsych.data.getLastTrialData().values()[0].response.fav_city;

        return (
          "Earlier you said your favorite city is " +
          favorite_city +
          ". What do you like most about " +
          favorite_city +
          "?"
        );
      },
      required: true,
      rows: 5,
      columns: 40,
      name: "city_reason"
    }
  ]
};

jsPsych.run([first_survey, follow_up_survey]);
```

---

### When Dynamic Parameters Cannot Be Used

Dynamic parameters do not work in the usual way when a plugin already expects a parameter to be a function.

Some plugin parameters are designed to receive functions.

In those cases, jsPsych will not evaluate the function before the trial starts.

Instead, the plugin itself will call that function during the trial.

Examples may include:

```text
canvas plugin stimulus functions
cloze plugin mistake functions
reconstruction plugin stimulus functions
```

The tutorial explains that if a parameter’s type in the plugin file is `ParameterType.FUNCTION`, then the function is required as the parameter value and will not be executed before the trial starts. :contentReference[oaicite:1]{index=1}

---

### Practical Rule

For most common parameters, a function means:

```text
jsPsych runs the function before the trial starts
↓
the returned value becomes the parameter value
```

For parameters that are supposed to be functions, a function means:

```text
the plugin keeps the function
↓
the plugin calls it during the trial
```

So, when in doubt, check the plugin documentation.

---

### Dynamic Parameters vs on_start

Dynamic parameters and `on_start` can both change trial behavior before the trial runs.

But they are used differently.

A dynamic parameter changes one parameter directly:

```js
stimulus: function() {
  return "New stimulus";
}
```

`on_start` can modify several trial properties at once:

```js
on_start: function(trial) {
  trial.stimulus = "New stimulus";
  trial.data.condition = "new_condition";
}
```

A practical distinction:

```text
Use dynamic parameters when one parameter needs to be calculated.

Use on_start when several parts of the trial need to be modified together.
```

---

### Dynamic Parameters vs on_finish

Dynamic parameters run before a trial starts.

`on_finish` runs after a trial ends.

```text
dynamic parameter
=
decides what the trial should show or use

on_finish
=
uses what happened during the trial to update data
```

Example:

```text
dynamic stimulus
=
show Correct or Wrong based on previous trial

on_finish
=
calculate whether the current response is correct
```

---

### Summary

Dynamic parameters allow trial parameters to be calculated during the experiment.

The basic form is:

```js
parameter_name: function() {
  return value;
}
```

The most important rule is:

```text
the function must return the value that jsPsych should use
```

Dynamic parameters are useful for:

```text
feedback
random timing
adaptive difficulty
changing data labels
personalized survey questions
stimuli based on previous responses
```

In my npm + Vite setup, use imported plugin names:

```js
type: htmlKeyboardResponse
```

instead of CDN-style names:

```js
type: jsPsychHtmlKeyboardResponse
```




---












## 5. Controlling Visual Appearance

In jsPsych, your experiment's style and formatting comes from the **CSS** rules in `jspsych.css` and additional custom CSS.  
You can change the appearance at the **trial level**, **experiment level**, or **globally** across experiments.

---

### Inline CSS

You can add **inline CSS** directly in the stimulus HTML:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: '<p style="font-size:30px;color:red;">hello world!</p>'
};
```

- Only affects the content of that trial.
- Dynamic parameters can also combine inline CSS with trial-specific variables:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: function() {
    return `<p style="font-size:30px;font-weight:bold;">${jsPsych.timelineVariable('text')}</p>`;
  }
};

const trial_procedure = {
  timeline: [trial],
  timeline_variables: [
    { text: 'Welcome' },
    { text: 'to' },
    { text: 'the' },
    { text: 'experiment!' }
  ]
};
```

---

### Using CSS Rules

Instead of inline CSS, you can define **CSS rules** in a separate stylesheet.

Create a file `my_experiment_style.css`:

```css
body {
  background-color: black;
}

.jspsych-display-element {
  font-size: 25px;
  color: white;
}

.jspsych-content {
  max-width: 80%;
}
```

Import it in your experiment JS file:

```js
import "./my_experiment_style.css";
```

This applies styling **across multiple trials** and is reusable for future experiments.

---

### Using `css_classes` Parameter

The `css_classes` parameter assigns one or more CSS classes to a trial container:

```css
.fixation { font-size: 90px; font-weight: bold; color: gray; }
.flanker-stimulus { font-size: 500%; color: teal; }
```

```js
const fixation_trial = {
  type: htmlKeyboardResponse,
  stimulus: '+',
  choices: "NO_KEYS",
  trial_duration: 500,
  css_classes: ['fixation']
};

const flanker_trial = {
  type: htmlKeyboardResponse,
  stimulus: '>>>>>',
  choices: ["ArrowLeft", "ArrowRight"],
  prompt: '<span id="prompt">Press the left or right arrow key.</span>',
  css_classes: ['flanker-stimulus']
};
```

- Classes can also be **dynamic**, using timeline variables:

```js
const trial_procedure = {
  timeline: [{
    type: htmlKeyboardResponse,
    stimulus: '<p id="stimulus">This is the stimulus.</p>',
    prompt: '<p>This text is not affected by the CSS class.</p>',
    css_classes: jsPsych.timelineVariable('css_classes')
  }],
  timeline_variables: [
    { css_classes: ['left-align'] },
    { css_classes: ['right-align'] }
  ]
};
```

---

### Multiple Class Names

You can assign multiple classes to combine styling:

```js
css_classes: ['left-align', 'teal']
```

```css
.left-align #stimulus { text-align: left; width: 600px; }
.right-align #stimulus { text-align: right; width: 600px; }
.teal #stimulus { color: teal; }
.purple #stimulus { color: purple; }
```

Example timeline variables:

```js
timeline_variables: [
  { css_classes: ['left-align','teal'], condition: 'left-teal' },
  { css_classes: ['right-align','teal'], condition: 'right-teal' },
  { css_classes: ['left-align','purple'], condition: 'left-purple' },
  { css_classes: ['right-align','purple'], condition: 'right-purple' }
];
```

---

### Tips for Working with CSS in npm + Vite

- Import your custom CSS in the JS file instead of `<link>` tags:

```js
import "./my_experiment_style.css";
```

- Use **developer tools** in the browser to inspect elements, find IDs or classes, and test style changes.
- Inline CSS overrides external CSS when both are applied.
- Be aware of **CSS specificity**: more specific selectors override less specific ones.
- Apply `.jspsych-btn` styles for consistent button appearance across trials:

```css
.jspsych-btn {
  padding: 20px 20px;
  font-size: 25px;
  border-color: black;
}
```

---

### Summary

- **Inline CSS:** quick, trial-specific styling.
- **CSS rules / external stylesheet:** reusable, experiment-wide styling.
- **`css_classes`:** assign classes per trial for flexible styling.
- **npm + Vite:** import CSS files instead of using CDN `<link>` or `<style>` tags in HTML.
- **Developer tools:** essential for inspecting and adjusting styles dynamically.




---










## 6. Data Storage, Aggregation, and Manipulation

In jsPsych, data can be stored **temporarily in memory** or **persistently on a server or database**.  

- **In-memory data:** exists only while the browser session is active.  
- **Persistent data:** stored on a server or database and survives after the experiment ends.  

jsPsych provides tools to work with **in-memory data**; permanent storage requires server-side code.

---

### Storing Data in jsPsych

jsPsych keeps a **centralized data collection** while the experiment runs.  

- Each trial automatically adds its data to this collection.  
- You can access all collected data using:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const allData = jsPsych.data.get();
```

- Plugins usually save standard trial info automatically.
- You can also **add extra metadata** using the `data` parameter or `addProperties()`.

---

### Adding Data to All Trials

Use `jsPsych.data.addProperties()` to append information to **every trial**:

```js
const subject_id = jsPsych.randomization.randomID(15);
const condition_assignment = jsPsych.randomization.sampleWithoutReplacement(
  ['conditionA', 'conditionB', 'conditionC'], 1
)[0];

jsPsych.data.addProperties({
  subject: subject_id,
  condition: condition_assignment
});
```

All subsequent trials will include `subject` and `condition` in their data.

---

### Adding Data to Specific Trials

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: 'Hello!',
  data: { stimulus_type: 'greeting' }
};
```

Nested timelines automatically inherit trial data:

```js
const block = {
  type: htmlKeyboardResponse,
  data: { stimulus_type: 'greeting' },
  timeline: [
    { stimulus: 'Hi!' },
    { stimulus: 'Hello again!' }
  ]
};
```

- You can **update data dynamically** in `on_finish`:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: 'Press f or j',
  choices: ['f','j'],
  data: { correct_response: 'f' },
  on_finish: function(data){
    data.correct = jsPsych.pluginAPI.compareKeys(data.response, data.correct_response);
  }
};
```

---

### Skipping Data Collection

For trials like fixation screens:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: '+',
  record_data: false
};
```

`record_data: false` prevents storing unnecessary data.

---

### Aggregating and Manipulating Data

`jsPsych.data.get()` returns a **data collection object** with methods for filtering, selecting, and calculating statistics.

- **Filter by trial type:**

```js
const data = jsPsych.data.get().filter({trial_type: 'html-keyboard-response'});
```

- **Filter by correctness:**

```js
const correctData = jsPsych.data.get().filter({correct: true});
```

- **Custom filtering:**

```js
const filtered = jsPsych.data.get().filterCustom(trial => trial.rt >= 100 && trial.rt <= 500);
```

- **Select a specific column and compute statistics:**

```js
const responseTimes = jsPsych.data.get().select('rt');
const meanRT = responseTimes.mean();
const medianRT = responseTimes.median();
const sdRT = responseTimes.sd();
```

- **Counting trials with a property:**

```js
const countCorrect = jsPsych.data.get().filter({correct: true}).count();
```

---

### Permanent Data Storage

#### Saving to a Server File

- You need a server to process requests (PHP example):

```js
function saveData(data){
  const xhr = new XMLHttpRequest();
  xhr.open('POST', 'write_data.php');
  xhr.setRequestHeader('Content-Type', 'application/json');
  xhr.send(JSON.stringify({filedata: data}));
}

jsPsych.init({
  on_finish: function() {
    saveData(jsPsych.data.get().csv());
  }
});
```

- The PHP file writes the JSON or CSV data to disk.  

#### Saving to a Database

- You can send data to MySQL or other databases using an endpoint (`write_data.php`) and `XMLHttpRequest` or `fetch()`:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: 'Trial',
  on_finish: function() {
    const xhr = new XMLHttpRequest();
    xhr.open('POST','write_data.php');
    xhr.setRequestHeader('Content-Type','application/json');
    xhr.send(jsPsych.data.get().json());
  }
};
```

- Use `async` or `call-function` plugin if the experiment must **wait until data is saved** before proceeding.

---

### Summary

- **In-memory data:** manipulate with `jsPsych.data.get()`, `filter()`, `select()`, etc.  
- **Trial-level data:** use `data` parameter and `on_finish` for dynamic properties.  
- **Global trial data:** `jsPsych.data.addProperties()` adds info to all trials.  
- **Permanent storage:** send data to server via `XMLHttpRequest`, `fetch()`, or `call-function` plugin.  
- Always use **imported plugin names** in npm + Vite:

```js
type: htmlKeyboardResponse
```

instead of CDN-style names like:

```js
type: jsPsychHtmlKeyboardResponse
```

This ensures full compatibility with your computer setup.



---









## 7. Simulation Modes

Simulation mode allows jsPsych to run an experiment automatically and generate artificial data, without requiring real participant input.  

### Why Use Simulation Mode

- Quickly test that the timeline works.
- Check trial order, conditional branches, and feedback logic.
- Generate example data.
- Preview long experiments rapidly.

---

### Setting Up for npm + Vite

Instead of CDN scripts, import plugins and CSS using npm:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";
```

Load your experiment JS file from `index.html`:

```html
<script type="module" src="./simulation_modes.js"></script>
```

- `jsPsychHtmlKeyboardResponse` → `htmlKeyboardResponse`
- `jsPsychImageKeyboardResponse` → `imageKeyboardResponse`

---

### Basic Use of Simulation Mode

- Normal mode: 

```js
jsPsych.run(timeline);
```

- Simulation mode:

```js
jsPsych.simulate(timeline);
```

Default simulation is **data-only**.

---

### Data-Only Mode

Generates trial data without visual display:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "<p>Hello!</p>",
  choices: ["f", "j"]
};

timeline.push(trial);

jsPsych.simulate(timeline, "data-only");
```

---

### Visual Mode

Runs the experiment on-screen while simulating participant actions:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: "<p>Welcome to the experiment.</p>",
  choices: [" "]
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "<p>Press F or J.</p>",
  choices: ["f", "j"]
};

timeline.push(welcome);
timeline.push(trial);

jsPsych.simulate(timeline, "visual");
```

---

### Trial-Level Simulation Options

You can control simulation behavior for individual trials with `simulation_options`:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "<p>Hello!</p>",
  choices: ["f", "j"],
  simulation_options: {
    data: { response: "f", rt: 500 },
    mode: "data-only",
    simulate: true
  }
};
```

- `data` → specify artificial data values.
- `mode` → override global simulation mode.
- `simulate` → set `false` to require manual response.

---

### Dynamic Simulation Options

Functions can generate randomized simulated data:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "<p>Hello!</p>",
  choices: ["f", "j"],
  simulation_options: {
    data: {
      rt: function() {
        return jsPsych.randomization.sampleExGaussian(500, 50, 1/100, true);
      }
    }
  }
};
```

---

### Experiment-Level Simulation Options

Define defaults or named simulation profiles:

```js
const simulation_options = {
  default: { data: { rt: 200 } },
  long_response: { data: { rt: function() { return jsPsych.randomization.sampleExGaussian(5000, 500, 1/500, true); } } }
};

jsPsych.simulate(timeline, "visual", simulation_options);
```

Assign a named profile to a trial:

```js
const slow_trial = {
  type: htmlKeyboardResponse,
  stimulus: "<p>This trial uses a long simulated RT.</p>",
  choices: ["f", "j"],
  simulation_options: "long_response"
};
```

---

### Using Simulation to Test Conditional Timelines

```js
const pre_if_trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press S to skip the next trial, or V to view it.",
  choices: ["s", "v"],
  simulation_options: { data: { response: "s", rt: 500 } }
};

const if_trial = {
  type: htmlKeyboardResponse,
  stimulus: "You chose to view this trial."
};

const if_node = {
  timeline: [if_trial],
  conditional_function: function() {
    const data = jsPsych.data.get().last(1).values()[0];
    return !jsPsych.pluginAPI.compareKeys(data.response, "s");
  }
};

const after_if_trial = {
  type: htmlKeyboardResponse,
  stimulus: "This is the trial after the conditional."
};

jsPsych.simulate([pre_if_trial, if_node, after_if_trial], "data-only");
```

- Simulate both branches by changing `response` in `simulation_options`.

---

### Key Takeaways

- Simulation mode automates participant responses.
- Two main modes:
  - **data-only** → generates data quickly without visuals.
  - **visual** → shows the experiment while simulating actions.
- Use `simulation_options` at the **trial level** for custom behavior.
- Use experiment-level options for default or named profiles.
- Always use **npm-imported plugin names** for Vite compatibility:

```js
type: htmlKeyboardResponse
type: imageKeyboardResponse
```

- Simulation mode is for **development and debugging**; real pilot testing is still necessary.




---








## 8. Running Experiments

A jsPsych experiment can be run in different ways:

```text
offline
online
local development server
```

The official tutorial distinguishes between running an experiment offline by opening the HTML file directly with the `file://` protocol and running it online from a web server with `http://` or `https://`.   

For my computer setup, I usually run jsPsych with:

```text
npm + Vite
```

---

### Running During Development

#### Using Vite Locally

For my setup, the normal way to test an experiment is:

```bash
npm run dev
```

This starts a local development server.

The terminal will show a local address, for example:

```text
http://localhost:5173/
```

Then I open that address in the browser.

This is the recommended way for my setup because:

```text
Vite handles module imports
↓
jsPsych and plugins are loaded from node_modules
↓
CSS imports work correctly
↓
media paths are served properly
```

---

#### Example Minimal Experiment

In `index.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Running jsPsych Experiment</title>
  </head>
  <body>
    <script type="module" src="./experiment.js"></script>
  </body>
</html>
```

In `experiment.js`:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "The experiment is running with npm + Vite."
};

jsPsych.run([trial]);
```

Run it with:

```bash
npm run dev
```

---

### Offline Running

#### Opening the HTML File Directly

The official tutorial says that an experiment can be run offline by opening the HTML file directly in the browser. This uses the `file://` protocol. 

For example:

```text
file:///Users/Felix/Documents/my_experiment/index.html
```

However, this is **not ideal** for my npm + Vite setup.

Because my experiment uses import statements such as:

```js
import { initJsPsych } from "jspsych";
```

the browser needs Vite to resolve these imports from `node_modules`.

Therefore, for my setup, I should usually avoid directly opening:

```text
index.html
```

by double-clicking it.

Instead, I should use:

```bash
npm run dev
```

---

#### Why Direct Offline Opening Is Limited

Direct offline opening may cause problems because:

```text
npm imports may not resolve correctly
media loading may behave differently
browser security rules may block some features
some jsPsych features may enter safe mode
```

So for learning and development, the better workflow is:

```text
open terminal
↓
cd into experiment folder
↓
npm run dev
↓
open Vite local URL
```

---

### Safe Mode

#### What Safe Mode Does

When jsPsych detects that an experiment is running with the `file://` protocol, it uses a **safe mode** to avoid browser security errors.

Browsers have CORS security rules, and when an experiment runs offline, some features that require loading local files may be blocked. jsPsych responds by automatically disabling some features that do not work in this context. 

In offline safe mode:

```text
Web Audio is disabled
video preloading is disabled
```

This means audio and video experiments may behave differently offline.

---

#### Safe Mode and npm + Vite

When I use:

```bash
npm run dev
```

the experiment is served through:

```text
http://localhost:5173/
```

not:

```text
file://
```

So jsPsych safe mode for `file://` is usually not relevant during normal Vite development.

This is another reason to use Vite rather than opening the HTML file directly.

---

#### override_safe_mode

Example:

```js
const jsPsych = initJsPsych({
  override_safe_mode: true
});
```

But in my normal npm + Vite workflow, I usually do not need this.

The practical rule is:

```text
Use npm run dev.
Do not rely on file://.
Avoid changing override_safe_mode unless there is a clear reason.
```

---

### Media Loading

#### Why Media Loading Matters

Media files include:

```text
images
audio files
video files
```

Media files may load quickly on my own computer, but more slowly when the experiment is online.

The tutorial warns that local testing may hide loading delays because local files load quickly, while remote server files must be transferred over the internet. 

This matters because loading delays can affect:

```text
stimulus display timing
response times
participant experience
```

---

#### Preloading Media in npm + Vite

For npm + Vite, use the preload plugin by importing it:

```js
import preload from "@jspsych/plugin-preload";
```

Then define a preload trial:

```js
const preload_trial = {
  type: preload,
  images: [
    "img/blue.png",
    "img/orange.png"
  ]
};
```

Add it at the beginning of the timeline:

```js
const timeline = [];

timeline.push(preload_trial);
```

Then add the rest of the experiment trials.

---

#### Complete Preloading Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import preload from "@jspsych/plugin-preload";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const preload_trial = {
  type: preload,
  images: [
    "img/blue.png",
    "img/orange.png"
  ]
};

const image_trial = {
  type: imageKeyboardResponse,
  stimulus: "img/blue.png",
  choices: ["f", "j"]
};

timeline.push(preload_trial);
timeline.push(image_trial);

jsPsych.run(timeline);
```

---

#### Testing Media Loading

Use the browser’s developer tools.

In Chrome:

```text
Developer Tools
↓
Network tab
↓
reload the experiment
↓
check when media files are loaded
```

This helps verify whether:

```text
media files load successfully
media files are preloaded before use
files are requested again during the experiment
large files cause delays
```

When testing online deployment, it is useful to test with a slower simulated internet connection in the Network tab.

---

### Permanent Data Storage

#### In-Memory Data

jsPsych stores data in the participant’s browser memory while the experiment is running.

This data can be accessed with:

```js
jsPsych.data.get()
```

For development, I can display the data at the end of the experiment:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

This is useful for checking whether the experiment records the expected data.

---

#### Saving Data Locally During Testing

During local testing, I can save data manually as a local file.

Example:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.get().localSave("csv", "test_data.csv");
  }
});
```

This saves the data as a CSV file on my computer.

Another option is to print the data to the browser console:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    console.log(jsPsych.data.get().csv());
  }
});
```

Or display it in the browser:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

---

#### Permanent Online Data Storage

For real data collection, data should be sent to a server or database.

jsPsych runs in the participant’s browser, so after the experiment finishes, the data must be sent from the browser back to a web server and stored in a database or file. 

This may involve:

```text
PHP script
database
JATOS
Cognition.run
Pavlovia
custom server
```

For local npm + Vite development, Vite only serves the experiment files. It does **not** automatically store participant data permanently.

So:

```text
npm run dev
=
good for local development

server/database/JATOS/etc.
=
needed for real online data collection
```

---

### URL Query Parameters

#### Why Use URL Variables

Sometimes the experiment needs information from the URL, such as:

```text
participant ID
session number
condition
difficulty level
```

For example, a URL might look like this:

```text
http://localhost:5173/?id=001&sess=2&diff=3
```

Then jsPsych can read these values.

---

#### Reading URL Variables

Example:

```js
const participant_id = jsPsych.data.getURLVariable("id");
const session = jsPsych.data.getURLVariable("sess");
const difficulty = jsPsych.data.getURLVariable("diff");
```

Then add them to all trials:

```js
jsPsych.data.addProperties({
  participant_id: participant_id,
  session: session,
  difficulty: difficulty
});
```

---

#### Complete URL Variable Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const participant_id = jsPsych.data.getURLVariable("id");
const session = jsPsych.data.getURLVariable("sess");
const difficulty = jsPsych.data.getURLVariable("diff");

jsPsych.data.addProperties({
  participant_id: participant_id,
  session: session,
  difficulty: difficulty
});

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial records URL variables."
};

jsPsych.run([trial]);
```

To test this locally with Vite, open a URL like:

```text
http://localhost:5173/?id=001&sess=2&diff=3
```

---

### Online Running

#### Hosting the Experiment Online

To run a jsPsych experiment online, the experiment files must be hosted on a public web server.

Participants access the experiment through a link such as:

```text
https://example.com/my_experiment/
```

When participants complete the experiment, the collected data are still initially stored in their browser memory.

The data must then be sent to a server, database, or experiment-hosting platform.

---

#### Online Hosting Options

The tutorial lists several options for running jsPsych online, including:

```text
Cognition.run
JATOS
Pavlovia
PsiTurk
Pushkin
custom server
```

Each option differs in how it handles:

```text
hosting experiment files
saving data
participant management
server setup
researcher interface
```

For beginners, platforms such as Cognition.run or JATOS may be easier than building a full custom server.

---

### Recruiting Participants

#### Common Recruitment Routes

Once an experiment is online, participants can be recruited through:

```text
institutional participant pools
SONA
Prolific
Amazon Mechanical Turk
social media
email invitations
```

Online platforms often use URL query parameters to pass participant information into the experiment and use completion URLs to mark studies as completed. 

---

#### Using Query Parameters for Recruitment

A recruitment platform may send a participant to a URL like:

```text
https://example.com/my_experiment/?participant=abc123
```

Then the experiment can read the ID:

```js
const participant = jsPsych.data.getURLVariable("participant");
```

Then save it to all trials:

```js
jsPsych.data.addProperties({
  participant: participant
});
```

This helps connect the jsPsych data with the recruitment platform’s participant records.

---

#### Completion URLs

Some recruitment systems provide a completion URL.

At the end of the experiment, the participant can be redirected to that URL.

Example:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    window.location.href = "https://completion-url.example.com";
  }
});
```

For real studies, the exact completion URL should come from the recruitment platform.

---

### Practical Workflow for My Computer

#### During Learning

Use:

```bash
npm run dev
```

Then open:

```text
http://localhost:5173/
```

Use:

```js
jsPsych.data.displayData();
```

to inspect the data.

---

#### During Local Testing

Use:

```js
jsPsych.data.get().localSave("csv", "test_data.csv");
```

to save data locally.

Use the browser developer tools to inspect:

```text
console
network
elements
sources
```

---

#### Before Online Deployment

Check:

```text
all files are in correct folders
media files preload correctly
data are saved correctly
URL variables are recorded
completion redirect works
experiment works on a remote server
```

---

#### For Real Data Collection

Use an online hosting and data-storage solution, such as:

```text
Cognition.run
JATOS
Pavlovia
custom server/database
```

Do not rely on Vite alone for real participant data collection.

---













## 9. Experiment-wide Settings

Experiment-wide settings are options set when calling `initJsPsych()`.

These settings affect the experiment as a whole, rather than only one trial.

For example, you can set:

```text
default inter-trial interval
minimum valid response time
maximum experiment width
progress bar settings
experiment-wide callbacks
audio settings
extensions
```

The tutorial explains that these options are specified in the object passed to `initJsPsych()`. 





---

### Basic Structure

#### Setting Options in `initJsPsych()`

Experiment-wide options are written inside the object passed to `initJsPsych()`.

```js
const jsPsych = initJsPsych({
  default_iti: 250,
  minimum_valid_rt: 100,
  experiment_width: 800
});
```

This means:

```text
default_iti: 250
=
add a 250 ms blank gap between trials

minimum_valid_rt: 100
=
ignore keyboard responses faster than 100 ms

experiment_width: 800
=
limit experiment content to 800 pixels wide
```

A simple full example:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  default_iti: 250,
  minimum_valid_rt: 100,
  experiment_width: 800,
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This experiment uses experiment-wide settings."
};

jsPsych.run([trial]);
```

---

### Controlling Where jsPsych Renders

#### Default Rendering Location

By default, jsPsych displays the experiment inside the page’s `<body>` element.

This is usually enough for simple experiments.

However, sometimes you may want to render the experiment inside a specific `<div>`.

This can be useful when:

```text
the page contains other content
the experiment is shown as a demo
you want more control over layout
you want to position the experiment inside a specific container
```

---

#### Using `display_element`

In `index.html`, create a target element:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Display Element Example</title>
  </head>
  <body>
    <div id="jspsych-target"></div>
    <script type="module" src="./experiment_settings.js"></script>
  </body>
</html>
```

Then in `experiment_settings.js`:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  display_element: "jspsych-target"
});

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This experiment is rendered inside a specific div."
};

jsPsych.run([trial]);
```

Here:

```js
display_element: "jspsych-target"
```

means:

```text
put the jsPsych experiment inside the element with id="jspsych-target"
```

---




### Understanding `jspsych-target`

In the following HTML code:

```html
<body>
  <div id="jspsych-target"></div>
  <script type="module" src="./experiment_settings.js"></script>
</body>
````

`jspsych-target` is the **ID name** of the `<div>` element.

This line:

```html
<div id="jspsych-target"></div>
```

means:

```text
Create an empty container on the webpage
and give this container the name "jspsych-target".
```

The name `jspsych-target` is not a built-in browser command or a special jsPsych keyword. It is simply a label chosen by the programmer.

The JavaScript file can then tell jsPsych to render the experiment inside this container:

```js
const jsPsych = initJsPsych({
  display_element: "jspsych-target"
});
```

This means:

```text
Find the HTML element whose id is "jspsych-target"
↓
Put the jsPsych experiment inside that element
```

The HTML ID and the `display_element` value must match:

```html
<div id="jspsych-target"></div>
```

matches:

```js
display_element: "jspsych-target"
```

You could use another name if you want:

```html
<div id="experiment-area"></div>
```

Then the JavaScript must use the same name:

```js
const jsPsych = initJsPsych({
  display_element: "experiment-area"
});
```

By default, this container does **not** have a fixed pixel size. If it is empty, it may have almost no visible height. Once jsPsych puts content inside it, the container expands according to that content.

If you want to define the area more clearly, you can use CSS:

```css
#jspsych-target {
  width: 800px;
  height: 600px;
  border: 2px solid black;
  margin: 0 auto;
}
```

This means:

```text
width: 800px
=
the experiment area is 800 pixels wide

height: 600px
=
the experiment area is 600 pixels tall

border
=
draws a visible border around the area

margin: 0 auto
=
centers the area horizontally
```

In my npm + Vite setup, this CSS can be placed in a file such as:

```text
my_experiment_style.css
```

and imported in the JavaScript file:

```js
import "./my_experiment_style.css";
```

The full logic is:

```text
HTML creates the container:
<div id="jspsych-target"></div>

CSS optionally defines its size and appearance:
#jspsych-target { width: 800px; height: 600px; }

jsPsych renders the experiment inside it:
display_element: "jspsych-target"
```











---



### Experiment Events

#### Experiment-wide Callback Functions

Several experiment-wide events can trigger functions.

These are different from trial-level callbacks such as `on_start` and `on_finish` inside a trial object.

Common experiment-wide callbacks include:

```text
on_finish
on_trial_start
on_trial_finish
on_data_update
on_interaction_data_update
on_close
```

These events as functions that can be triggered at different points during the experiment. 

---

#### `on_finish`

`on_finish` runs when the whole experiment ends.

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

This is useful for:

```text
displaying data
saving data
redirecting participants
printing data to console
```

Example:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    console.log(jsPsych.data.get().csv());
  }
});
```

---

#### `on_trial_start`

`on_trial_start` runs at the beginning of every trial.

```js
const jsPsych = initJsPsych({
  on_trial_start: function(trial) {
    console.log("A trial is starting.");
    console.log(trial);
  }
});
```

This can be useful for debugging.

For example, you can check which trial is about to run.

---

#### `on_trial_finish`

`on_trial_finish` runs at the end of every trial.

```js
const jsPsych = initJsPsych({
  on_trial_finish: function(data) {
    console.log("A trial just finished.");
    console.log(data);
  }
});
```

This is useful for checking trial data as the experiment runs.

---

#### `on_data_update`

`on_data_update` runs whenever new data is added to the jsPsych data object.

```js
const jsPsych = initJsPsych({
  on_data_update: function(data) {
    console.log("New data added:");
    console.log(data);
  }
});
```

This can be useful when you want to monitor data collection continuously.

---

#### `on_interaction_data_update`

`on_interaction_data_update` runs when interaction data are added.

Interaction data may include events such as:

```text
participant enters fullscreen
participant exits fullscreen
browser focus changes
```

Example:

```js
const jsPsych = initJsPsych({
  on_interaction_data_update: function(data) {
    console.log("Interaction event:");
    console.log(data);
  }
});
```

---

#### `on_close`

`on_close` runs right before the page closes.

```js
const jsPsych = initJsPsych({
  on_close: function() {
    console.log("The experiment page is closing.");
  }
});
```

This may be useful if a participant closes the experiment early.

However, because the page is closing, there may not be enough time to complete complex data-saving operations.

---

### Default Inter-trial Interval

#### Setting `default_iti`

By default, the next trial begins immediately after the previous trial ends.

You can add an experiment-wide blank gap using `default_iti`.

```js
const jsPsych = initJsPsych({
  default_iti: 500
});
```

This means:

```text
after every trial
↓
show a blank screen for 500 ms
↓
start the next trial
```

Example:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  default_iti: 500,
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const trial_1 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 1"
};

const trial_2 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 2"
};

jsPsych.run([trial_1, trial_2]);
```

There will be a 500 ms blank screen between the two trials.

---

#### Trial-level `post_trial_gap` vs `default_iti`

A trial can also have its own `post_trial_gap`.

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial has its own post-trial gap.",
  post_trial_gap: 1000
};
```

Practical distinction:

```text
default_iti
=
general gap for the whole experiment

post_trial_gap
=
specific gap after one trial
```

If a trial has `post_trial_gap`, it overrides the general `default_iti` for that trial.

---

### Experiment Width

#### Setting `experiment_width`

By default, jsPsych content can take up the full width of the display element.

You can limit the maximum width using `experiment_width`.

```js
const jsPsych = initJsPsych({
  experiment_width: 750
});
```

This means:

```text
experiment content will not exceed 750 pixels wide
```

This is useful for:

```text
making text easier to read
keeping stimuli centered
creating a consistent display across screens
preventing overly wide paragraphs
```

Example:

```js
const jsPsych = initJsPsych({
  experiment_width: 750
});
```

---

### Minimum Valid Response Time

#### Setting `minimum_valid_rt`

By default, jsPsych treats any keyboard response time as valid.

You can set a minimum valid response time.

```js
const jsPsych = initJsPsych({
  minimum_valid_rt: 100
});
```

This means:

```text
keyboard responses faster than 100 ms are ignored
```

This is useful because extremely fast responses may reflect:

```text
accidental key presses
holding down a key
responses made before stimulus processing
```

Example:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  minimum_valid_rt: 100
});

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press F or J.",
  choices: ["f", "j"]
};

jsPsych.run([trial]);
```

The tutorial notes that this setting applies to keyboard responses, not to button or slider responses. :contentReference[oaicite:2]{index=2}

---

### Case-sensitive Responses

#### Default Case-insensitive Behavior

By default, jsPsych converts key choices and responses to lowercase.

This means:

```text
"a" and "A" are treated as the same response
```

This is often useful because researchers usually care about the physical key, not whether Shift or Caps Lock was used.

For example:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press A.",
  choices: ["a"]
};
```

If the participant presses uppercase `A`, jsPsych will still treat it as `a` by default.

---

#### Setting `case_sensitive_responses`

If you want uppercase and lowercase letters to be treated differently, use:

```js
const jsPsych = initJsPsych({
  case_sensitive_responses: true
});
```

This means:

```text
"a" and "A" are different responses
```

Example:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  case_sensitive_responses: true,
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press lowercase a, not uppercase A.",
  choices: ["a"]
};

jsPsych.run([trial]);
```

This setting applies to keyboard response listeners, such as keyboard-response plugins.

It does not apply to typed text responses in plugins such as survey-text or cloze.

---

### Audio Settings

#### `use_webaudio`

jsPsych uses the WebAudio API by default for audio files.

WebAudio gives more precise timing for audio onset and response times.

You can turn it off using:

```js
const jsPsych = initJsPsych({
  use_webaudio: false
});
```

This means:

```text
use HTML5 audio instead of WebAudio
```

jsPsych uses WebAudio by default, but offline safe mode may switch to HTML5 audio to avoid browser security errors. 

---

#### Audio and npm + Vite

In my normal workflow, I run experiments with:

```bash
npm run dev
```

This serves the experiment through:

```text
http://localhost:5173/
```

So the experiment is not running through `file://`.

Therefore, offline safe mode is usually less relevant when using Vite.

Still, if an experiment has audio, it should be carefully tested in the final deployment environment.

---

### Safe Mode

#### What Safe Mode Does

When jsPsych detects that the experiment is running offline through `file://`, it switches to safe mode.

In safe mode:

```text
WebAudio is disabled
video preloading is disabled
```

This avoids CORS-related browser errors.

---

#### `override_safe_mode`

You can override safe mode with:

```js
const jsPsych = initJsPsych({
  override_safe_mode: true
});
```

But in my npm + Vite workflow, I usually should not need this.

Practical rule:

```text
Use npm run dev for local testing.
Avoid opening index.html directly.
Do not change override_safe_mode unless there is a clear reason.
```

---

### Progress Bar

#### Displaying a Progress Bar

jsPsych can display a progress bar at the top of the screen.

An automatic or manually updated progress bar can be displayed, and that the default text is “Completion Progress.” 

A basic setup may look like this:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true
});
```

You can change the progress bar text with:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  message_progress_bar: "Experiment Progress"
});
```

Example:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  show_progress_bar: true,
  message_progress_bar: "Experiment Progress"
});

const trial_1 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 1"
};

const trial_2 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 2"
};

jsPsych.run([trial_1, trial_2]);
```

---

### Exclusion Criteria

#### Browser-based Exclusion

Exclusion criteria can be specified based on browser features, such as display size and whether certain features are available. 

This is useful when an experiment requires:

```text
minimum screen size
keyboard input
audio support
fullscreen support
specific browser features
```

This topic is usually handled in the separate tutorial on browser-feature-based exclusion.

At this stage, remember the main idea:

```text
some experiments should not run unless the participant’s device/browser is suitable
```

---

### Extensions

#### Adding Extensions in npm + Vite

Extensions are modules that add functionality across plugins.

For example:

```text
eye tracking
browser interaction tracking
additional data collection
```

The tutorial explains that extensions must be specified when initializing the experiment with `initJsPsych()`. :contentReference[oaicite:6]{index=6}

In CDN-style code, the tutorial may use something like:

```js
extensions: [
  { type: jsPsychExtensionWebgazer }
]
```

In npm + Vite, the extension should be imported.

A general pattern is:

```js
import { initJsPsych } from "jspsych";
import webgazerExtension from "@jspsych/extension-webgazer";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  extensions: [
    {
      type: webgazerExtension
    }
  ]
});
```

The exact package name and import name depend on the extension.

---

### Complete Example with Several Settings

#### Full npm + Vite Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  default_iti: 250,
  minimum_valid_rt: 100,
  experiment_width: 800,
  show_progress_bar: true,
  message_progress_bar: "Experiment Progress",
  on_trial_start: function(trial) {
    console.log("Trial started:", trial);
  },
  on_trial_finish: function(data) {
    console.log("Trial finished:", data);
  },
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: "Welcome to the experiment. Press any key to begin."
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial uses experiment-wide settings.",
  choices: ["f", "j"]
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: "The experiment is finished. Press any key to see the data."
};

timeline.push(welcome);
timeline.push(trial);
timeline.push(end);

jsPsych.run(timeline);
```

---

### Practical Learning Strategy

#### What to Learn First

At this stage, focus on these settings first:

```text
on_finish
default_iti
experiment_width
minimum_valid_rt
show_progress_bar
message_progress_bar
```

These are common and easy to understand.

---

#### What to Learn Later

The following settings are useful but more advanced:

```text
display_element
use_webaudio
override_safe_mode
extensions
browser-based exclusion criteria
on_close
on_interaction_data_update
```

These become important when your experiment becomes more complex.

---










## 10. Event-related Callback Functions

Event-related callback functions allow jsPsych to run custom JavaScript functions when certain events happen during an experiment.

For example, you may want to run a function:

```text
when the experiment starts
when a trial starts
when a trial finishes
when data are updated
when a timeline starts
when a timeline finishes
when the participant closes the page
```

A callback function is useful because it lets the experiment respond to events dynamically.

In simple terms:

```text
event happens
↓
callback function runs
```

For example:

```text
trial ends
↓
calculate whether response was correct
↓
save correctness to trial data
```

---



### Two Main Places for Callback Functions

#### Experiment-level Callbacks

Experiment-level callbacks are defined inside `initJsPsych()`.

They apply to the whole experiment.

For example:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

Common experiment-level callbacks include:

```text
on_finish
on_trial_start
on_trial_finish
on_data_update
on_interaction_data_update
on_close
```

These callbacks are useful when you want to monitor or control the whole experiment.

---

#### Trial-level Callbacks

Trial-level callbacks are defined inside a trial object.

They apply only to that specific trial.

For example:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press F or J.",
  choices: ["f", "j"],
  on_finish: function(data) {
    console.log(data);
  }
};
```

Common trial-level callbacks include:

```text
on_start
on_load
on_finish
```

These callbacks are useful when you want to change, inspect, or score a particular trial.

---

### `on_finish` for a Trial

#### What It Does

The trial-level `on_finish` callback runs when a specific trial ends.

It receives the data object from that trial.

The data object is editable, so you can add new information to the trial data.

A common use is to score whether the participant’s response was correct.

---

#### Example: Scoring a Trial

```js
const trial = {
  type: imageKeyboardResponse,
  stimulus: "img/imgA.png",
  choices: ["f", "j"],
  data: {
    correct_response: "j"
  },
  on_finish: function(data) {
    if (jsPsych.pluginAPI.compareKeys(data.response, "j")) {
      data.correct = true;
    } else {
      data.correct = false;
    }
  }
};
```

This means:

```text
trial ends
↓
check participant response
↓
compare response with correct key
↓
add correct: true or correct: false to the data
```

A shorter version is:

```js
const trial = {
  type: imageKeyboardResponse,
  stimulus: "img/imgA.png",
  choices: ["f", "j"],
  data: {
    correct_response: "j"
  },
  on_finish: function(data) {
    data.correct = jsPsych.pluginAPI.compareKeys(
      data.response,
      data.correct_response
    );
  }
};
```

---

#### Why This Is Useful

Without `on_finish`, the data may contain:

```text
response
rt
stimulus
trial_type
trial_index
```

With `on_finish`, you can add:

```text
correct
condition
score
feedback_type
custom labels
```

For example, after the trial, the data may include:

```json
{
  "stimulus": "img/imgA.png",
  "response": "j",
  "rt": 642,
  "correct_response": "j",
  "correct": true
}
```

---

### `on_finish` for the Whole Experiment

#### What It Does

The experiment-level `on_finish` callback runs after all trials in the experiment have finished.

It is defined inside `initJsPsych()`.

This is commonly used to:

```text
display data
save data
print data to console
redirect the participant
show final information
```

---

#### Example: Display Data at the End

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

This displays all data in the browser after the experiment ends.

---

#### Example: Print Data to Console

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    console.log(jsPsych.data.get().csv());
  }
});
```

This prints the data as CSV text in the browser console.

---

#### Example: Save Data Locally During Testing

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.get().localSave("csv", "test_data.csv");
  }
});
```

This is useful during local testing.

---

### Difference Between Trial `on_finish` and Experiment `on_finish`

#### Basic Difference

There are two different kinds of `on_finish`.

```text
trial-level on_finish
=
runs after one trial

experiment-level on_finish
=
runs after the whole experiment
```

Trial-level example:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press F.",
  choices: ["f"],
  on_finish: function(data) {
    data.trial_finished = true;
  }
};
```

Experiment-level example:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

---

#### Practical Rule

Use trial-level `on_finish` when you want to modify data from one trial.

Use experiment-level `on_finish` when you want to do something after the whole experiment is over.

```text
trial-level on_finish
=
score response, add trial data, update condition

experiment-level on_finish
=
save all data, display all data, redirect participant
```

---

### `on_start` for a Trial

#### What It Does

The trial-level `on_start` callback runs right before a trial begins.

It receives the trial object.

The trial object is editable, so changes made in `on_start` affect the upcoming trial.

---

#### Example: Change a Stimulus Before the Trial Starts

```js
const trial = {
  type: imageKeyboardResponse,
  stimulus: "img/imgA.png",
  choices: ["f", "j"],
  on_start: function(trial) {
    console.log("The trial is about to start.");
    trial.stimulus = "img/imgB.png";
  }
};
```

This means:

```text
trial is about to start
↓
change stimulus from imgA.png to imgB.png
↓
show imgB.png
```

The participant will see:

```text
imgB.png
```

not:

```text
imgA.png
```

---

#### When to Use `on_start`

Use `on_start` when you need to change the trial immediately before it begins.

For example:

```text
adjust difficulty based on previous performance
change stimulus based on condition
update trial metadata
select a stimulus dynamically
modify several trial properties together
```

For simple fixed trials, `on_start` is usually unnecessary.

---

### `on_load`

#### What It Does

The `on_load` callback runs after the trial has loaded.

This usually means the trial has already been drawn on the screen, but participant interaction or timed events have not yet finished.

It is useful when you need to interact with the page elements after they exist in the browser.

---

#### Example: Log When a Trial Loads

```js
const trial = {
  type: imageKeyboardResponse,
  stimulus: "img/imgA.png",
  choices: ["f", "j"],
  on_load: function() {
    console.log("The trial just finished loading.");
  }
};
```

---

#### Example: Change an Image After Loading

```js
const trial = {
  type: imageKeyboardResponse,
  stimulus: "img/imgA.png",
  choices: ["f", "j"],
  on_load: function() {
    setTimeout(function() {
      document.querySelector("img").src = "img/imgB.png";
    }, 500);
  }
};
```

This means:

```text
show imgA.png
↓
wait 500 ms
↓
change image to imgB.png
```

The display timeline is:

| Time | Display |
|---|---|
| 0–500 ms | `imgA.png` |
| after 500 ms | `imgB.png` |

---

#### When to Use `on_load`

Use `on_load` when the HTML elements must already exist on the page before you modify them.

Examples:

```text
change an image after it appears
modify page elements
start an animation
apply special DOM manipulation
initialize something that depends on visible page elements
```

For most ordinary trials, you do not need `on_load`.

---

### `on_trial_start`

#### What It Does

`on_trial_start` is an experiment-level callback.

It is declared inside `initJsPsych()`.

It runs at the start of every trial in the experiment.

It runs before the trial-specific `on_start`.

---

#### Example: Log Every Trial Start

```js
const jsPsych = initJsPsych({
  on_trial_start: function(trial) {
    console.log("A trial just started.");
    console.log(trial);
  }
});
```

This is useful for debugging.

You can see which trial is about to run.

---

#### Example: Add Current Score at the Start of Each Trial

```js
let current_score = 0;

const jsPsych = initJsPsych({
  on_trial_start: function(trial) {
    trial.data = trial.data || {};
    trial.data.score_at_start_of_trial = current_score;
    console.log("A trial just started.");
  }
});
```

This means:

```text
before each trial starts
↓
add current score to the trial data
```

The line:

```js
trial.data = trial.data || {};
```

ensures that `trial.data` exists before adding a new property.

---

#### Difference Between `on_trial_start` and Trial `on_start`

Both happen before a trial begins, but they are used at different levels.

```text
on_trial_start
=
experiment-level
runs before every trial

on_start
=
trial-level
runs only for one specific trial
```

Order:

```text
on_trial_start
↓
trial-level on_start
↓
trial runs
```

Use `on_trial_start` for general behavior across all trials.

Use trial-level `on_start` for behavior specific to one trial.

---

### `on_trial_finish`

#### What It Does

`on_trial_finish` is an experiment-level callback.

It runs at the end of every trial.

It runs after the trial-specific `on_finish`.

It receives the data object from the trial.

---

#### Example: Log Every Trial’s Data

```js
const jsPsych = initJsPsych({
  on_trial_finish: function(data) {
    console.log("A trial just ended.");
    console.log(JSON.stringify(data));
  }
});
```

This is useful for monitoring data as the experiment runs.

---

#### Difference Between `on_trial_finish` and Trial `on_finish`

Both happen after a trial ends.

But they are used at different levels.

```text
trial-level on_finish
=
specific to one trial

on_trial_finish
=
runs after every trial
```

Order:

```text
trial ends
↓
trial-level on_finish
↓
on_trial_finish
↓
on_data_update
```

Use trial-level `on_finish` to score or modify a specific trial.

Use `on_trial_finish` to monitor every trial generally.

---

### `on_data_update`

#### What It Does

`on_data_update` is an experiment-level callback.

It runs whenever new data are added to the jsPsych data object.

It happens after:

```text
trial-level on_finish
on_trial_finish
```

This means data modifications made in those callbacks are already included.

---

#### Example: Log Newly Added Data

```js
const jsPsych = initJsPsych({
  on_data_update: function(data) {
    console.log("Just added new data:");
    console.log(JSON.stringify(data));
  }
});
```

This receives the data that were just written.

---

#### When to Use `on_data_update`

Use `on_data_update` when you want to respond whenever data are saved.

For example:

```text
send each trial’s data to a server
monitor data collection
debug data updates
save data incrementally
```

For beginner local testing, `on_finish` is usually simpler.

For online experiments, `on_data_update` can be useful if you want to save data trial by trial.

---

### `on_close`

#### What It Does

`on_close` is declared inside `initJsPsych()`.

It runs when the participant leaves or closes the page, before the page content is removed from browser memory.

It can be used to attempt to save data if the participant exits early.

---

#### Example: Attempt to Save Data on Close

```js
const jsPsych = initJsPsych({
  on_close: function() {
    const data = jsPsych.data.get().json();
    console.log("Page is closing. Current data:");
    console.log(data);
  }
});
```

In a real online experiment, this might send the data to a server.

---

#### Important Limitation

`on_close` happens when the page is closing.

That means there may not be enough time to complete complex data-saving operations.

So `on_close` can be helpful, but it should not be the only data-saving strategy for important experiments.

A better strategy for online studies is often:

```text
save data during the experiment
or
save data at the end using a reliable server method
```

---

### `on_timeline_start`

#### What It Does

`on_timeline_start` is declared inside a timeline node.

It runs when that timeline starts.

If the timeline has a `conditional_function`, the conditional function runs first.

The `on_timeline_start` callback runs only if the conditional function returns `true`.

---

#### Example: Timeline Start

```js
const trial_1 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 1"
};

const trial_2 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 2"
};

const procedure = {
  timeline: [trial_1, trial_2],
  on_timeline_start: function() {
    console.log("This timeline has started.");
  }
};
```

Then run:

```js
jsPsych.run([procedure]);
```

This means:

```text
timeline node starts
↓
print message to console
↓
run trial_1
↓
run trial_2
```

---

#### With a Conditional Function

```js
const procedure = {
  timeline: [trial_1, trial_2],
  conditional_function: function() {
    console.log("This conditional function will execute first.");
    return true;
  },
  on_timeline_start: function() {
    console.log("This timeline has started.");
  }
};
```

Order:

```text
conditional_function
↓
if true, on_timeline_start
↓
timeline runs
```

If `conditional_function` returns `false`, the timeline is skipped.

---

### `on_timeline_finish`

#### What It Does

`on_timeline_finish` is declared inside a timeline node.

It runs when that timeline ends.

---

#### Example: Timeline Finish

```js
const procedure = {
  timeline: [trial_1, trial_2],
  on_timeline_finish: function() {
    console.log("This timeline has finished.");
  }
};
```

This means:

```text
run trial_1
↓
run trial_2
↓
timeline node ends
↓
run on_timeline_finish
```

---

#### Timeline Variables Example

```js
const image_trial = {
  type: imageKeyboardResponse,
  stimulus: jsPsych.timelineVariable("stimulus"),
  choices: ["f", "j"]
};

const procedure = {
  timeline: [image_trial],
  timeline_variables: [
    { stimulus: "img/person-1.jpg" },
    { stimulus: "img/person-2.jpg" },
    { stimulus: "img/person-3.jpg" },
    { stimulus: "img/person-4.jpg" }
  ],
  on_timeline_finish: function() {
    console.log("This timeline has finished.");
  }
};
```

This means:

```text
show person-1
show person-2
show person-3
show person-4
then run on_timeline_finish
```

---

### Order of Callback Functions

#### Trial-level and Experiment-level Order

A useful order to remember is:

```text
on_trial_start
↓
trial-level on_start
↓
trial loads
↓
trial-level on_load
↓
participant responds / trial ends
↓
trial-level on_finish
↓
on_trial_finish
↓
on_data_update
```

This order helps explain why different callbacks are useful for different purposes.

---

#### Example of Callback Order

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_trial_start: function() {
    console.log("1. on_trial_start");
  },
  on_trial_finish: function() {
    console.log("5. on_trial_finish");
  },
  on_data_update: function() {
    console.log("6. on_data_update");
  },
  on_finish: function() {
    console.log("7. experiment on_finish");
    jsPsych.data.displayData();
  }
});

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press any key.",
  on_start: function() {
    console.log("2. trial on_start");
  },
  on_load: function() {
    console.log("3. trial on_load");
  },
  on_finish: function() {
    console.log("4. trial on_finish");
  }
};

jsPsych.run([trial]);
```

You can open the browser console to see the callback order.

---

### Complete npm + Vite Example

#### Full Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";

let current_score = 0;

const jsPsych = initJsPsych({
  on_trial_start: function(trial) {
    trial.data = trial.data || {};
    trial.data.score_at_start_of_trial = current_score;
    console.log("A trial is starting.");
  },
  on_trial_finish: function(data) {
    console.log("A trial ended.");
    console.log(data);
  },
  on_data_update: function(data) {
    console.log("New data added.");
    console.log(data);
  },
  on_finish: function() {
    jsPsych.data.displayData();
  },
  on_close: function() {
    console.log("The page is closing.");
    console.log(jsPsych.data.get().json());
  }
});

const timeline = [];

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: "Welcome. Press any key to begin."
};

const image_trial = {
  type: imageKeyboardResponse,
  stimulus: "img/imgA.png",
  choices: ["f", "j"],
  data: {
    correct_response: "j",
    task: "image-response"
  },
  on_start: function(trial) {
    console.log("Image trial is about to start.");
  },
  on_load: function() {
    console.log("Image trial has loaded.");
  },
  on_finish: function(data) {
    data.correct = jsPsych.pluginAPI.compareKeys(
      data.response,
      data.correct_response
    );

    if (data.correct) {
      current_score += 1;
    }
  }
};

const feedback = {
  type: htmlKeyboardResponse,
  stimulus: function() {
    const last_trial = jsPsych.data.get().last(1).values()[0];

    if (last_trial.correct) {
      return "<p>Correct!</p>";
    } else {
      return "<p>Wrong.</p>";
    }
  },
  trial_duration: 1000
};

const procedure = {
  timeline: [image_trial, feedback],
  on_timeline_start: function() {
    console.log("The image-response procedure has started.");
  },
  on_timeline_finish: function() {
    console.log("The image-response procedure has finished.");
  }
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: "The experiment is over. Press any key to see the data."
};

timeline.push(welcome);
timeline.push(procedure);
timeline.push(end);

jsPsych.run(timeline);
```

---

### Practical Learning Strategy

#### What to Learn First

At this stage, focus on these callbacks first:

```text
trial-level on_finish
experiment-level on_finish
on_trial_start
on_trial_finish
```

These are common and useful for most experiments.

---

#### What to Learn Later

Learn these after you are comfortable with the basic callbacks:

```text
on_load
on_close
on_data_update
on_timeline_start
on_timeline_finish
```

These are useful for more complex experiments.

---

### Summary

Callback functions allow jsPsych to run custom JavaScript code when specific events happen.

The most important distinction is:

```text
trial-level callbacks
=
apply to one trial

experiment-level callbacks
=
apply to the whole experiment
```

Common trial-level callbacks:

```text
on_start
on_load
on_finish
```

Common experiment-level callbacks:

```text
on_trial_start
on_trial_finish
on_data_update
on_finish
on_close
```

Common timeline-level callbacks:

```text
on_timeline_start
on_timeline_finish
```

For my npm + Vite setup, always use imported plugin names:

```js
type: htmlKeyboardResponse
type: imageKeyboardResponse
```

not CDN-style names:

```js
type: jsPsychHtmlKeyboardResponse
type: jsPsychImageKeyboardResponse
```

The practical rule is:

```text
Use on_start before a trial begins.
Use on_load after the trial is loaded.
Use trial-level on_finish after one trial ends.
Use on_trial_finish after every trial.
Use on_data_update after new data are saved.
Use experiment-level on_finish after the whole experiment ends.
```


---








## 11. Record Browser Interactions

In online experiments, participants may not always stay focused on the experiment page.

For example, they may:

```text
click another browser tab
switch to another application
leave the experiment window
return to the experiment window
exit fullscreen mode
enter fullscreen mode again
```

jsPsych can automatically record these browser interaction events.

This information is stored separately from the main trial data and can be accessed with:

```js
jsPsych.data.getInteractionData()
```

---




### What Browser Interactions Are Recorded?

#### Focus and Blur Events

jsPsych records when the participant leaves or returns to the experiment window.

The two key events are:

```text
blur
focus
```

`blur` means:

```text
the participant left the experiment window
```

For example:

```text
clicked another tab
clicked another application
opened another window
```

`focus` means:

```text
the participant returned to the experiment window
```

This is useful because leaving the experiment page may affect task performance.

For example, a participant may miss instructions, delay responses, or become distracted.

---

#### Fullscreen Events

If the experiment uses fullscreen mode, jsPsych can also record:

```text
fullscreenenter
fullscreenexit
```

`fullscreenenter` means:

```text
the participant entered fullscreen mode
```

`fullscreenexit` means:

```text
the participant exited fullscreen mode
```

This is useful if your experiment requires fullscreen presentation.

For example, fullscreen mode may be important for:

```text
visual perception experiments
reaction-time tasks
experiments requiring controlled display layout
tasks where participants should avoid multitasking
```

---

### Structure of Interaction Data

#### Interaction Event Object

Each browser interaction event is recorded as an object.

The structure looks like this:

```js
{
  event: "focus",
  trial: 12,
  time: 1240543
}
```

This contains three main pieces of information:

```text
event
trial
time
```

---

#### `event`

The `event` property records what happened.

Possible values include:

```text
focus
blur
fullscreenenter
fullscreenexit
```

Example:

```js
event: "blur"
```

This means the participant left the experiment window.

---

#### `trial`

The `trial` property records the index of the active trial when the event happened.

Example:

```js
trial: 12
```

This means the event happened while trial 12 was active.

This helps identify where in the experiment the participant became distracted or exited fullscreen.

---

#### `time`

The `time` property records when the event happened.

Example:

```js
time: 1240543
```

This means the event occurred 1,240,543 ms after the experiment started.

In seconds, this is approximately:

```text
1240.543 seconds
```

This can help you locate when the participant left or returned to the experiment.

---

### Accessing Interaction Data

#### `jsPsych.data.getInteractionData()`

Browser interaction data are not stored in the same place as ordinary trial data.

Ordinary trial data are accessed with:

```js
jsPsych.data.get()
```

Interaction data are accessed with:

```js
jsPsych.data.getInteractionData()
```

Example:

```js
const interaction_data = jsPsych.data.getInteractionData();
console.log(interaction_data);
```

This prints all recorded browser interaction events to the console.

---

#### Displaying Interaction Data at the End

You can display interaction data at the end of the experiment.

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    console.log("Main trial data:");
    console.log(jsPsych.data.get().json());

    console.log("Browser interaction data:");
    console.log(jsPsych.data.getInteractionData().json());
  }
});
```

This allows you to inspect both:

```text
main experiment data
browser interaction data
```

---

### Using `on_interaction_data_update`

#### What It Does

`on_interaction_data_update` is an experiment-wide callback function.

It is defined inside `initJsPsych()`.

It runs whenever a new browser interaction event is recorded.

Example:

```js
const jsPsych = initJsPsych({
  on_interaction_data_update: function(data) {
    console.log(JSON.stringify(data));
  }
});
```

This means:

```text
participant leaves the page or returns
↓
jsPsych records the event
↓
on_interaction_data_update runs
↓
the new event is printed to the console
```

---

#### Why Use `on_interaction_data_update`

This callback is useful when you want to respond immediately to browser interaction events.

For example, you may want to:

```text
log the event immediately
warn the participant
save interaction data continuously
track fullscreen violations
debug participant behavior
```

For beginner-level use, it is often enough to simply inspect the data at the end.

For more advanced experiments, you may use this callback to react during the experiment.

---

### Complete Example: Recording Focus and Blur

#### npm + Vite Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_interaction_data_update: function(data) {
    console.log("Interaction event:");
    console.log(data);
  },
  on_finish: function() {
    console.log("Main data:");
    console.log(jsPsych.data.get().json());

    console.log("Interaction data:");
    console.log(jsPsych.data.getInteractionData().json());

    jsPsych.data.displayData();
  }
});

const timeline = [];

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>During this experiment, try clicking another browser tab and then returning.</p>
    <p>jsPsych will record when the page loses and regains focus.</p>
    <p>Press any key to continue.</p>
  `
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is the main trial.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>The experiment is finished.</p>
    <p>Press any key to see the data.</p>
  `
};

timeline.push(welcome);
timeline.push(trial);
timeline.push(end);

jsPsych.run(timeline);
```

To test this:

```text
run npm run dev
open the experiment
start the trial
click another tab or application
return to the experiment
finish the experiment
check the console
```

You should see interaction events such as:

```text
blur
focus
```

---

### Recording Fullscreen Interactions

#### Using the Fullscreen Plugin

To record fullscreen enter and exit events, the experiment should use fullscreen mode.

First install the fullscreen plugin if it is not already installed:

```bash
npm install @jspsych/plugin-fullscreen
```

Then import it:

```js
import fullscreen from "@jspsych/plugin-fullscreen";
```

---

#### Complete Fullscreen Example

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import fullscreen from "@jspsych/plugin-fullscreen";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_interaction_data_update: function(data) {
    console.log("Interaction event:");
    console.log(data);
  },
  on_finish: function() {
    console.log("Interaction data:");
    console.log(jsPsych.data.getInteractionData().json());

    jsPsych.data.displayData();
  }
});

const timeline = [];

const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true,
  message: "<p>The experiment will switch to fullscreen mode.</p>",
  button_label: "Enter fullscreen"
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>The experiment is now in fullscreen mode.</p>
    <p>Try pressing Escape to exit fullscreen.</p>
    <p>Then press F or J to finish the trial.</p>
  `,
  choices: ["f", "j"]
};

const exit_fullscreen = {
  type: fullscreen,
  fullscreen_mode: false,
  delay_after: 0
};

timeline.push(enter_fullscreen);
timeline.push(trial);
timeline.push(exit_fullscreen);

jsPsych.run(timeline);
```

This can record events such as:

```text
fullscreenenter
fullscreenexit
```

---

### Interaction Data vs Trial Data

#### Main Trial Data

Main trial data record what happens in experimental trials.

For example:

```text
stimulus
response
reaction time
correctness
trial type
condition
```

Access main trial data with:

```js
jsPsych.data.get()
```

---

#### Interaction Data

Interaction data record browser-level behavior.

For example:

```text
focus
blur
fullscreenenter
fullscreenexit
```

Access interaction data with:

```js
jsPsych.data.getInteractionData()
```

The distinction is:

```text
trial data
=
what participant did in the task

interaction data
=
what participant did with the browser/window
```

Both types of data can be useful.

---

### Why Interaction Data Matter

#### Detecting Distraction

If a participant leaves the experiment window many times, this may indicate distraction.

For example:

```text
blur
focus
blur
focus
blur
focus
```

This may suggest that the participant was switching between the experiment and another task.

---

#### Detecting Fullscreen Violations

If the experiment requires fullscreen mode, `fullscreenexit` events may indicate that the participant did not follow the intended display setup.

For example:

```text
fullscreenenter
fullscreenexit
```

This may matter for experiments requiring precise visual presentation.

---

#### Interpreting Unusual Data

Interaction data can help explain unusual trial data.

For example:

```text
very long reaction time
+
blur event during the trial
=
participant may have left the window before responding
```

This does not automatically mean the data should be excluded, but it gives useful context.

---

### Using Interaction Data in Analysis

#### Possible Analysis Questions

Interaction data can answer questions such as:

```text
Did the participant leave the experiment window?
How often did the participant leave?
During which trial did the participant leave?
Did the participant exit fullscreen?
How long after the experiment started did the event happen?
```

---

#### Example: Count Blur Events

At the end of the experiment:

```js
const interaction_data = jsPsych.data.getInteractionData();

const blur_count = interaction_data
  .filter({ event: "blur" })
  .count();

console.log("Number of blur events:", blur_count);
```

This counts how many times the participant left the experiment window.

---

#### Example: Count Fullscreen Exits

```js
const interaction_data = jsPsych.data.getInteractionData();

const fullscreen_exit_count = interaction_data
  .filter({ event: "fullscreenexit" })
  .count();

console.log("Number of fullscreen exits:", fullscreen_exit_count);
```

This counts how many times the participant exited fullscreen mode.

---

#### Example: Add Interaction Summary to Main Data

At the end of the experiment, you may want to add a summary of interaction behavior.

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    const interaction_data = jsPsych.data.getInteractionData();

    const blur_count = interaction_data
      .filter({ event: "blur" })
      .count();

    const fullscreen_exit_count = interaction_data
      .filter({ event: "fullscreenexit" })
      .count();

    jsPsych.data.addProperties({
      blur_count: blur_count,
      fullscreen_exit_count: fullscreen_exit_count
    });

    jsPsych.data.displayData();
  }
});
```

This adds summary variables to the main data:

```text
blur_count
fullscreen_exit_count
```

---










## 12. Media Preloading

Media preloading means loading image, audio, or video files before they are needed in the experiment.

If a media file is already loaded into the participant’s browser memory, it can be displayed or played more quickly during the experiment. This is especially important for reaction-time experiments, where delays in image or audio presentation may affect timing measurements. 

For example, if an experiment uses these files:

```text
img/blue.png
img/orange.png
audio/hello.mp3
video/sample_video.mp4
```

it is usually better to preload them before the main trials begin.

---

#### Important Note for My Computer Setup

On my computer, jsPsych is used with **npm + Vite**, not CDN scripts.

So I should import the preload plugin like this:

```js
import preload from "@jspsych/plugin-preload";
```

A typical JavaScript file begins like this:

```js
import { initJsPsych } from "jspsych";
import preload from "@jspsych/plugin-preload";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";
```

In npm + Vite, I should write:

```js
type: preload
```

not:

```js
type: jsPsychPreload
```

And I should write:

```js
type: imageKeyboardResponse
```

not:

```js
type: jsPsychImageKeyboardResponse
```

---

### Why Preloading Is Important

#### Without Preloading

If a media file is not preloaded, the browser may need to download it when the trial starts.

This can cause problems such as:

```text
image appears late
audio starts late
video pauses before playing
reaction time is measured inaccurately
participant sees a blank screen
experiment flow is interrupted
```

For example:

```text
trial starts
↓
browser begins loading image
↓
image appears after delay
↓
participant responds
```

The recorded reaction time may no longer accurately reflect the time from image onset.

---

#### With Preloading

If a media file is preloaded, the browser already has the file in memory.

The sequence becomes:

```text
preload image before experiment trial
↓
trial starts
↓
image appears quickly
↓
participant responds
```

This makes the experiment smoother and timing more reliable.

---

### Basic Preload Trial

#### Importing the Preload Plugin

First, install the preload plugin if needed:

```bash
npm install @jspsych/plugin-preload
```

Then import it in your JavaScript file:

```js
import preload from "@jspsych/plugin-preload";
```

---

#### Manual Image Preloading

A simple preload trial looks like this:

```js
const preload_trial = {
  type: preload,
  images: ["img/blue.png", "img/orange.png"]
};
```

This means:

```text
before the main experiment starts
↓
load blue.png and orange.png into browser memory
```

Then add the preload trial to the timeline before the trials that use those images:

```js
timeline.push(preload_trial);
```

---

### Complete Example: Preloading Images

#### npm + Vite Example

```js
import { initJsPsych } from "jspsych";
import preload from "@jspsych/plugin-preload";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const preload_trial = {
  type: preload,
  images: ["img/blue.png", "img/orange.png"]
};

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: "Welcome. Press any key to begin."
};

const image_trial = {
  type: imageKeyboardResponse,
  stimulus: "img/blue.png",
  choices: ["f", "j"]
};

timeline.push(preload_trial);
timeline.push(welcome);
timeline.push(image_trial);

jsPsych.run(timeline);
```

The timeline order is:

```text
preload media
↓
show welcome message
↓
show image trial
```

This is the usual structure when the experiment uses image files.

---

### Automatic Preloading

#### What Automatic Preloading Does

jsPsych can automatically detect media files used in standard plugin parameters.

For example, if an image trial uses:

```js
stimulus: "img/file1.png"
```

then jsPsych can find this file and preload it automatically.

To use automatic preloading, set:

```js
auto_preload: true
```

---

#### Example: Automatic Preloading

```js
import { initJsPsych } from "jspsych";
import preload from "@jspsych/plugin-preload";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const preload_trial = {
  type: preload,
  auto_preload: true
};

const image_trial = {
  type: imageKeyboardResponse,
  stimulus: "img/file1.png",
  choices: ["f", "j"]
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: "Done. Press any key to finish."
};

jsPsych.run([preload_trial, image_trial, end]);
```

Here, jsPsych checks the timeline passed to:

```js
jsPsych.run([preload_trial, image_trial, end]);
```

and automatically finds media files used in standard plugin parameters.

---

### Manual Preloading

#### When Manual Preloading Is Needed

Automatic preloading does not always detect media files.

Manual preloading is needed when media files are:

```text
embedded inside an HTML string
returned by a function
used through timeline variables
created dynamically
not passed directly as standard plugin parameters
```

For these cases, you should list the media files yourself.

---

#### Example: Image Embedded in HTML

This image may not be detected automatically:

```js
const image_trial = {
  type: htmlKeyboardResponse,
  stimulus: '<img src="img/file1.png">'
};
```

Because the image path is inside an HTML string, it is better to preload it manually:

```js
const preload_trial = {
  type: preload,
  images: ["img/file1.png"]
};
```

---

#### Complete Example: Manual Preloading for HTML Image

```js
import { initJsPsych } from "jspsych";
import preload from "@jspsych/plugin-preload";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const preload_trial = {
  type: preload,
  images: ["img/file1.png"]
};

const image_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Look at the image.</p>
    <img src="img/file1.png">
    <p>Press any key to continue.</p>
  `
};

jsPsych.run([preload_trial, image_trial]);
```

---

### Manual Preloading with Timeline Variables

#### Why This May Be Needed

When media files are used through timeline variables, it is often safer to manually preload them.

Example:

```js
stimulus: jsPsych.timelineVariable("stimulus")
```

The actual file path is stored in `timeline_variables`.

Manual preloading makes the file list explicit.

---

#### Example: Timeline Variables with Manual Preloading

```js
import { initJsPsych } from "jspsych";
import preload from "@jspsych/plugin-preload";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const images = [
  "img/blue.png",
  "img/orange.png"
];

const preload_trial = {
  type: preload,
  images: images
};

const image_trial = {
  type: imageKeyboardResponse,
  stimulus: jsPsych.timelineVariable("stimulus"),
  choices: ["f", "j"],
  data: {
    correct_response: jsPsych.timelineVariable("correct_response")
  }
};

const test_procedure = {
  timeline: [image_trial],
  timeline_variables: [
    {
      stimulus: "img/blue.png",
      correct_response: "f"
    },
    {
      stimulus: "img/orange.png",
      correct_response: "j"
    }
  ],
  randomize_order: true
};

jsPsych.run([preload_trial, test_procedure]);
```

The preload list is:

```js
const images = [
  "img/blue.png",
  "img/orange.png"
];
```

The timeline variables use the same file paths:

```js
stimulus: "img/blue.png"
stimulus: "img/orange.png"
```

This ensures the files are loaded before the test trials begin.

---

### Audio and Video Preloading

#### Audio Files

To preload audio files, use the `audio` parameter:

```js
const preload_trial = {
  type: preload,
  audio: ["audio/hello.mp3", "audio/beep.mp3"]
};
```

If you use an audio response plugin, import it in npm + Vite style:

```js
import audioKeyboardResponse from "@jspsych/plugin-audio-keyboard-response";
```

Then use:

```js
type: audioKeyboardResponse
```

---

#### Video Files

To preload video files, use the `video` parameter:

```js
const preload_trial = {
  type: preload,
  video: ["video/sample_video.mp4"]
};
```

If you use a video response plugin, import it in npm + Vite style:

```js
import videoKeyboardResponse from "@jspsych/plugin-video-keyboard-response";
```

Then use:

```js
type: videoKeyboardResponse
```

---

#### Important Note about Video Preloading

Video preloading may not work when the experiment is opened offline by double-clicking the HTML file.

In my npm + Vite setup, I normally run the experiment with:

```bash
npm run dev
```

and open a local server URL such as:

```text
http://localhost:5173/
```

This is better than opening `index.html` directly.

For real online data collection, the experiment should be hosted on a proper server or platform.

---

### Combining Automatic and Manual Preloading

#### Why Combine Them?

Sometimes an experiment contains both:

```text
media files that jsPsych can detect automatically
media files that jsPsych cannot detect automatically
```

In that case, combine:

```js
auto_preload: true
```

with manual file lists.

---

#### Example: Combining Automatic and Manual Preloading

```js
const preload_trial = {
  type: preload,
  auto_preload: true,
  images: ["img/embedded_image.png"],
  audio: ["audio/dynamic_sound.mp3"]
};
```

This means:

```text
automatically preload detectable media files
+
manually preload embedded_image.png and dynamic_sound.mp3
```

Duplicate file names are removed automatically, so listing the same file more than once does not usually increase loading time. :contentReference[oaicite:1]{index=1}

---

### Preloading in Batches

#### Why Use Batches?

Some experiments use many large media files.

Preloading all files at the beginning may cause problems:

```text
long waiting time at the start
slow loading on weak internet connections
loading errors
browser cache problems
participant frustration
```

A better strategy is to preload files close to when they are needed.

For example:

```text
preload block 1 images
↓
run block 1
↓
preload block 2 images
↓
run block 2
```

---

#### Example: Batch Preloading

```js
import { initJsPsych } from "jspsych";
import preload from "@jspsych/plugin-preload";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const block_1 = {
  timeline: [
    {
      type: imageKeyboardResponse,
      stimulus: "img/file1.png",
      choices: ["f", "j"]
    },
    {
      type: imageKeyboardResponse,
      stimulus: "img/file2.png",
      choices: ["f", "j"]
    }
  ]
};

const block_2 = {
  timeline: [
    {
      type: imageKeyboardResponse,
      stimulus: "img/file3.png",
      choices: ["f", "j"]
    },
    {
      type: imageKeyboardResponse,
      stimulus: "img/file4.png",
      choices: ["f", "j"]
    }
  ]
};

const preload_1 = {
  type: preload,
  trials: [block_1]
};

const preload_2 = {
  type: preload,
  trials: [block_2]
};

jsPsych.run([
  preload_1,
  block_1,
  preload_2,
  block_2
]);
```

The structure is:

```text
preload files for block 1
↓
run block 1
↓
preload files for block 2
↓
run block 2
```

This is useful for experiments with many or large files.

---

### Batch Preloading with Manual File Lists

#### Example

If files are used through timeline variables, you can create separate arrays for each block.

```js
const images_block_1 = [
  "img/file1.png",
  "img/file2.png"
];

const images_block_2 = [
  "img/file3.png",
  "img/file4.png"
];

const preload_1 = {
  type: preload,
  images: images_block_1
};

const preload_2 = {
  type: preload,
  images: images_block_2
};
```

Then place each preload trial before the correct block:

```js
jsPsych.run([
  preload_1,
  block_1,
  preload_2,
  block_2
]);
```

This makes the experiment load files in smaller groups.

---

### Preloading Progress Bar

#### Default Behavior

The preload plugin usually displays a progress bar while files are loading.

This tells the participant that the experiment is loading.

The progress bar includes files loaded through:

```text
auto_preload
trials
images
audio
video
```

---

#### Hiding the Progress Bar

If only a few files are being preloaded, the progress bar may appear and disappear very quickly.

This may confuse participants.

You can hide it:

```js
const preload_trial = {
  type: preload,
  auto_preload: true,
  show_progress_bar: false
};
```

---

#### Custom Loading Message

You can add a custom loading message:

```js
const preload_trial = {
  type: preload,
  auto_preload: true,
  message: "Please wait while the experiment loads. This may take a few moments."
};
```

If the progress bar is shown, the message appears above it.

---

### Loading Time Limits

#### `max_load_time`

It is often useful to set a maximum loading time.

For example:

```js
const preload_trial = {
  type: preload,
  auto_preload: true,
  max_load_time: 60000
};
```

This means:

```text
try to preload files
↓
wait up to 60,000 ms
↓
60,000 ms = 1 minute
```

If loading is not finished within the time limit, this counts as a loading problem.

---

#### Why Use a Time Limit?

Without a time limit, a participant may wait too long if a file cannot load.

A time limit helps avoid:

```text
participants being stuck indefinitely
unclear loading failures
long waiting times
```

---

### Loading and Error Messages

#### Custom Error Message

You can show a custom message if loading fails:

```js
const preload_trial = {
  type: preload,
  auto_preload: true,
  error_message: "The experiment failed to load. Please contact the researcher."
};
```

This message appears if preloading fails and the experiment is not allowed to continue after the error.

---

#### Detailed Error Messages for Debugging

During testing, detailed errors are useful:

```js
const preload_trial = {
  type: preload,
  auto_preload: true,
  show_detailed_errors: true
};
```

This can show which file failed to load.

This is useful when checking problems such as:

```text
wrong file path
missing image file
wrong folder name
incorrect file extension
server loading problem
```

For final participant-facing studies, detailed technical errors may be less appropriate.

---

### Handling Preloading Errors

#### Default Behavior

By default, if preloading fails, the preload trial can stop with an error.

This is often useful because the experiment should not continue if important files are missing.

For example, a reaction-time task should not continue if the stimulus images cannot load.

---

#### Continue After Error

You can allow the experiment to continue even if one or more files fail to load:

```js
const preload_trial = {
  type: preload,
  auto_preload: true,
  continue_after_error: true
};
```

This means:

```text
if loading fails
↓
do not stop immediately
↓
continue the experiment
```

But you should then check the preload trial data to decide what to do.

---

#### Checking Whether Preloading Succeeded

The preload trial data can include information about:

```text
whether loading succeeded
whether loading timed out
which image files failed
which audio files failed
which video files failed
```

A simple beginner-friendly approach is to inspect the data at the end:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

For more advanced control, use a conditional timeline after the preload trial.

---

### `on_success` and `on_error`

#### Tracking Individual Files

The preload plugin also allows callbacks for individual files.

Use `on_success` when a file loads successfully:

```js
let file_load_count = 0;

const preload_trial = {
  type: preload,
  auto_preload: true,
  on_success: function(file) {
    file_load_count++;
    console.log("Loaded:", file);
  }
};
```

Use `on_error` when a file fails to load:

```js
let file_error_count = 0;

const preload_trial = {
  type: preload,
  auto_preload: true,
  on_error: function(file) {
    file_error_count++;
    console.log("Error:", file);
  }
};
```

You can combine them:

```js
let file_load_count = 0;
let file_error_count = 0;

const preload_trial = {
  type: preload,
  auto_preload: true,
  on_success: function(file) {
    file_load_count++;
    console.log("Loaded:", file);
  },
  on_error: function(file) {
    file_error_count++;
    console.log("Error:", file);
  }
};
```

These callbacks are useful for testing and debugging loading behavior.

---

### Complete Practical Example

#### Simple Reaction-time Style Example

```js
import { initJsPsych } from "jspsych";
import preload from "@jspsych/plugin-preload";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const images = [
  "img/blue.png",
  "img/orange.png"
];

const preload_trial = {
  type: preload,
  images: images,
  message: "Please wait while the experiment loads.",
  show_progress_bar: true,
  max_load_time: 60000,
  error_message: "The experiment failed to load. Please contact the researcher.",
  show_detailed_errors: true
};

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>Press any key to begin.</p>
  `
};

const test_trial = {
  type: imageKeyboardResponse,
  stimulus: jsPsych.timelineVariable("stimulus"),
  choices: ["f", "j"],
  data: {
    correct_response: jsPsych.timelineVariable("correct_response")
  },
  on_finish: function(data) {
    data.correct = jsPsych.pluginAPI.compareKeys(
      data.response,
      data.correct_response
    );
  }
};

const test_procedure = {
  timeline: [test_trial],
  timeline_variables: [
    {
      stimulus: "img/blue.png",
      correct_response: "f"
    },
    {
      stimulus: "img/orange.png",
      correct_response: "j"
    }
  ],
  randomize_order: true,
  repetitions: 5
};

const debrief = {
  type: htmlKeyboardResponse,
  stimulus: function() {
    const trials = jsPsych.data.get().filter({ trial_type: "image-keyboard-response" });
    const correct_trials = trials.filter({ correct: true });

    const accuracy = Math.round(
      correct_trials.count() / trials.count() * 100
    );

    const rt = Math.round(
      correct_trials.select("rt").mean()
    );

    return `
      <p>You responded correctly on ${accuracy}% of trials.</p>
      <p>Your average response time was ${rt} ms.</p>
      <p>Press any key to finish.</p>
    `;
  }
};

timeline.push(preload_trial);
timeline.push(welcome);
timeline.push(test_procedure);
timeline.push(debrief);

jsPsych.run(timeline);
```

---

### Common Mistakes

#### Mistake 1: Forgetting to Import the Preload Plugin

Incorrect:

```js
const preload_trial = {
  type: preload,
  images: ["img/blue.png"]
};
```

without:

```js
import preload from "@jspsych/plugin-preload";
```

Correct:

```js
import preload from "@jspsych/plugin-preload";
```

---

#### Mistake 2: Using CDN Plugin Names

Incorrect for npm + Vite:

```js
type: jsPsychPreload
```

Correct for npm + Vite:

```js
type: preload
```

---

#### Mistake 3: Wrong File Path

Incorrect:

```js
images: ["blue.png"]
```

if the file is actually inside the `img` folder.

Correct:

```js
images: ["img/blue.png"]
```

The file path should match the project folder structure:

```text
experiment_folder/
├── index.html
├── experiment.js
├── img/
│   ├── blue.png
│   └── orange.png
```

---

#### Mistake 4: Preload Trial Comes Too Late

Incorrect:

```js
timeline.push(image_trial);
timeline.push(preload_trial);
```

Correct:

```js
timeline.push(preload_trial);
timeline.push(image_trial);
```

The preload trial should appear before the trials that need the media files.

---





## 13. Fullscreen Experiments

### What is Fullscreen mode?
Fullscreen mode means that the experiment fills the whole browser screen.

This can be useful when you want participants to focus on the experiment and avoid distractions from other browser tabs, toolbars, or desktop windows.

In jsPsych, fullscreen mode is controlled by the fullscreen plugin.

In my npm + Vite setup, I should import the fullscreen plugin like this:

```js
import fullscreen from "@jspsych/plugin-fullscreen";
```

Then I use:

```js
type: fullscreen
```

not:

```js
type: jsPsychFullscreen
```

---

#### Important Note for My Computer Setup

Because I use npm + Vite, a fullscreen experiment usually begins like this:

```js
import { initJsPsych } from "jspsych";
import fullscreen from "@jspsych/plugin-fullscreen";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";
```

If the fullscreen plugin is not installed yet, install it first:

```bash
npm install @jspsych/plugin-fullscreen
```

Then run the experiment with:

```bash
npm run dev
```

and open the Vite local server URL, such as:

```text
http://localhost:5173/
```

---

### Basic Fullscreen Structure

#### Entering Fullscreen Mode

To enter fullscreen mode, use:

```js
const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true
};
```

This means:

```text
switch the experiment into fullscreen mode
```

The plugin will show a button, and the participant must click the button to enter fullscreen mode.

This is required by web browsers for security reasons.

---

#### Exiting Fullscreen Mode

To exit fullscreen mode, use:

```js
const exit_fullscreen = {
  type: fullscreen,
  fullscreen_mode: false
};
```

This means:

```text
leave fullscreen mode
```

So the basic structure is:

```text
enter fullscreen
↓
run fullscreen trials
↓
exit fullscreen
↓
continue with normal trials
```

---

### Complete npm + Vite Example

```js
import { initJsPsych } from "jspsych";
import fullscreen from "@jspsych/plugin-fullscreen";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true
};

const fullscreen_trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial will be in fullscreen mode."
};

const exit_fullscreen = {
  type: fullscreen,
  fullscreen_mode: false
};

const normal_trial = {
  type: htmlKeyboardResponse,
  stimulus: "This trial will NOT be in fullscreen mode."
};

timeline.push(enter_fullscreen);
timeline.push(fullscreen_trial);
timeline.push(exit_fullscreen);
timeline.push(normal_trial);

jsPsych.run(timeline);
```

The timeline is:

```text
enter_fullscreen
↓
fullscreen_trial
↓
exit_fullscreen
↓
normal_trial
```

---

### Why the Participant Must Click a Button

Web browsers do not allow a webpage to enter fullscreen mode automatically.

This is a security rule.

So this code:

```js
const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true
};
```

does not immediately force fullscreen mode.

Instead, the fullscreen plugin shows a button. The participant must click the button to enter fullscreen mode.

The logic is:

```text
fullscreen trial starts
↓
plugin shows a button
↓
participant clicks the button
↓
browser enters fullscreen mode
```

This is normal behavior.

---

### Custom Fullscreen Message and Button

You can customize the message and button label.

```js
const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true,
  message: `
    <p>The experiment will switch to fullscreen mode.</p>
    <p>Please stay in fullscreen mode until the experiment ends.</p>
  `,
  button_label: "Enter fullscreen"
};
```

This is more participant-friendly than showing the default message.

---

### Exiting Fullscreen with No Delay

When leaving fullscreen mode, you may want the next trial to start immediately.

```js
const exit_fullscreen = {
  type: fullscreen,
  fullscreen_mode: false,
  delay_after: 0
};
```

This means:

```text
exit fullscreen
↓
do not add an extra delay
↓
continue to the next trial
```

---

### Example with Instructions

```js
import { initJsPsych } from "jspsych";
import fullscreen from "@jspsych/plugin-fullscreen";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const timeline = [];

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>The next screen will ask you to enter fullscreen mode.</p>
    <p>Press any key to continue.</p>
  `
};

const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true,
  message: `
    <p>Please click the button below to enter fullscreen mode.</p>
    <p>This helps keep the experiment display consistent.</p>
  `,
  button_label: "Enter fullscreen"
};

const task_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This trial is shown in fullscreen mode.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

const exit_fullscreen = {
  type: fullscreen,
  fullscreen_mode: false,
  delay_after: 0
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>The experiment is finished.</p>
    <p>You are no longer in fullscreen mode.</p>
    <p>Press any key to see the data.</p>
  `
};

timeline.push(welcome);
timeline.push(enter_fullscreen);
timeline.push(task_trial);
timeline.push(exit_fullscreen);
timeline.push(end);

jsPsych.run(timeline);
```

---

### Safari Limitation

Safari does not support keyboard input when the browser is in fullscreen mode.

Because of this, jsPsych does not launch fullscreen mode on Safari.

If the experiment is opened in Safari, trials using the fullscreen plugin are ignored.

This matters because many jsPsych tasks require keyboard responses.

Practical note:

```text
For keyboard-based experiments, avoid relying on fullscreen mode in Safari.
```

For testing, it is usually safer to use Chrome or Firefox.

---

### Fullscreen Mode and Browser Interaction Data

Fullscreen events can also be recorded as browser interaction data.

For example, jsPsych may record:

```text
fullscreenenter
fullscreenexit
```

You can inspect this with:

```js
jsPsych.data.getInteractionData()
```

Example:

```js
const jsPsych = initJsPsych({
  on_interaction_data_update: function(data) {
    console.log("Interaction event:");
    console.log(data);
  },
  on_finish: function() {
    console.log(jsPsych.data.getInteractionData().json());
    jsPsych.data.displayData();
  }
});
```

This can help you check whether a participant exited fullscreen mode during the experiment.

---

### Complete Example with Fullscreen Interaction Tracking

```js
import { initJsPsych } from "jspsych";
import fullscreen from "@jspsych/plugin-fullscreen";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_interaction_data_update: function(data) {
    console.log("Interaction event:");
    console.log(data);
  },
  on_finish: function() {
    console.log("Main data:");
    console.log(jsPsych.data.get().json());

    console.log("Interaction data:");
    console.log(jsPsych.data.getInteractionData().json());

    jsPsych.data.displayData();
  }
});

const timeline = [];

const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true,
  message: `
    <p>The experiment will switch to fullscreen mode.</p>
    <p>Please do not exit fullscreen until the experiment ends.</p>
  `,
  button_label: "Enter fullscreen"
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This trial is in fullscreen mode.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

const exit_fullscreen = {
  type: fullscreen,
  fullscreen_mode: false,
  delay_after: 0
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>The experiment has exited fullscreen mode.</p>
    <p>Press any key to finish.</p>
  `
};

timeline.push(enter_fullscreen);
timeline.push(trial);
timeline.push(exit_fullscreen);
timeline.push(end);

jsPsych.run(timeline);
```

---

### Common Mistakes

#### Mistake 1: Using CDN Plugin Names

Incorrect for npm + Vite:

```js
type: jsPsychFullscreen
```

Correct for npm + Vite:

```js
type: fullscreen
```

---

#### Mistake 2: Forgetting to Import the Plugin

Incorrect:

```js
const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true
};
```

without:

```js
import fullscreen from "@jspsych/plugin-fullscreen";
```

Correct:

```js
import fullscreen from "@jspsych/plugin-fullscreen";
```

---

#### Mistake 3: Expecting Fullscreen to Start Automatically

The browser requires a user action.

So fullscreen mode starts only after the participant clicks the fullscreen button.

This is normal.

---

#### Mistake 4: Testing Fullscreen Keyboard Tasks in Safari

Safari does not support keyboard input in fullscreen mode.

For keyboard response experiments, test in Chrome or Firefox.

---

### Summary

Fullscreen experiments use the fullscreen plugin.

In npm + Vite, import it like this:

```js
import fullscreen from "@jspsych/plugin-fullscreen";
```

To enter fullscreen mode:

```js
const enter_fullscreen = {
  type: fullscreen,
  fullscreen_mode: true
};
```

To exit fullscreen mode:

```js
const exit_fullscreen = {
  type: fullscreen,
  fullscreen_mode: false
};
```

The basic timeline is:

```js
timeline.push(enter_fullscreen);
timeline.push(task_trial);
timeline.push(exit_fullscreen);
timeline.push(end);
```

Important points:

```text
Browsers require the participant to click a button to enter fullscreen.
Safari does not support keyboard input in fullscreen mode.
Fullscreen enter and exit events can be recorded in interaction data.
Use type: fullscreen, not type: jsPsychFullscreen.
```









---




## 14. Eye Tracking

### WebGazer
Eye tracking is one of the most important jsPsych functions for my research.

jsPsych supports webcam-based eye tracking through **WebGazer**. WebGazer uses the participant’s webcam to detect eye features and then predicts gaze location on the screen. The system needs calibration because it must learn how the participant’s eye features correspond to known screen positions. 


In simple terms:

```text
webcam records eye features
↓
participant calibrates by looking at or clicking known points
↓
WebGazer learns the relationship between eye features and screen position
↓
experiment records estimated gaze position during trials
```

---

#### Important Note for My Computer Setup

My jsPsych projects use **npm + Vite**, so most jsPsych plugins and extensions should be imported in the JavaScript file.

However, WebGazer itself is different.

`webgazer.js` is not part of the jsPsych npm packages. Therefore, it must be loaded separately with a `<script>` tag in `index.html`. 

So for eye tracking, my setup combines two things:

```text
index.html
=
loads webgazer.js with a script tag

experiment.js
=
imports jsPsych, plugins, and the WebGazer extension with npm/Vite imports
```

---

### Overall Structure of a WebGazer Experiment

A typical WebGazer experiment has these stages:

```text
1. Load WebGazer
2. Initialize jsPsych with the WebGazer extension
3. Ask for camera permission
4. Initialize the camera
5. Give calibration instructions
6. Run calibration
7. Give validation instructions
8. Run validation
9. Recalibrate if accuracy is too low
10. Run the main eye-tracking trials
11. Save or inspect gaze data
```

This is more complex than a simple keyboard-response experiment because eye tracking requires camera access, calibration, and validation.

---

### Step 1: Load `webgazer.js` in `index.html`

Because `webgazer.js` is not imported through npm, it should be loaded in `index.html`.

A simple `index.html` can look like this:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>WebGazer Eye Tracking Experiment</title>

    <script src="https://cdn.jsdelivr.net/gh/jspsych/jspsych@jspsych@7.0.0/examples/js/webgazer/webgazer.js"></script>
  </head>

  <body>
    <script type="module" src="./webgazer_experiment.js"></script>
  </body>
</html>
```

The important line is:

```html
<script src="https://cdn.jsdelivr.net/gh/jspsych/jspsych@jspsych@7.0.0/examples/js/webgazer/webgazer.js"></script>
```

This loads WebGazer before the main experiment JavaScript file runs.

---

### Step 2: Install the Required jsPsych Packages

For an eye-tracking experiment, I may need these packages:

```bash
npm install @jspsych/extension-webgazer
npm install @jspsych/plugin-webgazer-init-camera
npm install @jspsych/plugin-webgazer-calibrate
npm install @jspsych/plugin-webgazer-validate
npm install @jspsych/plugin-html-button-response
npm install @jspsych/plugin-html-keyboard-response
npm install @jspsych/plugin-image-keyboard-response
npm install @jspsych/plugin-preload
```

If some of them are already installed, npm will simply confirm or update them.

---

### Step 3: Import Plugins and the WebGazer Extension

In `webgazer_experiment.js`, use npm + Vite imports:

```js
import { initJsPsych } from "jspsych";

import preload from "@jspsych/plugin-preload";
import htmlButtonResponse from "@jspsych/plugin-html-button-response";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";

import webgazerInitCamera from "@jspsych/plugin-webgazer-init-camera";
import webgazerCalibrate from "@jspsych/plugin-webgazer-calibrate";
import webgazerValidate from "@jspsych/plugin-webgazer-validate";
import webgazerExtension from "@jspsych/extension-webgazer";

import "jspsych/css/jspsych.css";
```

In npm + Vite setup, use names such as:

```js
type: webgazerInitCamera
type: webgazerCalibrate
type: webgazerValidate
type: webgazerExtension
```

not CDN-style names such as:

```js
type: jsPsychWebgazerInitCamera
type: jsPsychWebgazerCalibrate
type: jsPsychWebgazerValidate
type: jsPsychExtensionWebgazer
```

---

### Step 4: Initialize jsPsych with the WebGazer Extension

The WebGazer extension must be added when calling `initJsPsych()`.

```js
const jsPsych = initJsPsych({
  extensions: [
    {
      type: webgazerExtension
    }
  ],
  on_finish: function() {
    jsPsych.data.displayData();
  }
});
```

This makes the WebGazer extension available to the experiment.

The extension does not automatically track every trial. It must also be added to the specific trials where gaze data should be collected.

---

### Step 5: Initialize the Camera

Before collecting gaze data, the experiment must request camera access and help the participant position their face.

The plugin for this is:

```js
webgazerInitCamera
```

Example:

```js
const init_camera = {
  type: webgazerInitCamera
};
```

This trial shows the camera feed and checks whether the participant’s face is positioned properly.

This plugin also triggers the browser to request webcam permission if permission has not already been granted. 

---

### Step 6: Add Camera Instructions

Before asking for camera permission, it is useful to explain why the camera is needed.

```js
const camera_instructions = {
  type: htmlButtonResponse,
  stimulus: `
    <p>In this experiment, we will use your webcam for eye tracking.</p>
    <p>The webcam will be used to estimate where you are looking on the screen.</p>
    <p>Please allow camera access on the next screen.</p>
    <p>It may take a few seconds for the camera to initialize.</p>
  `,
  choices: ["Got it"]
};
```

This should come before the camera initialization trial.

---

### Step 7: Calibration

Calibration teaches WebGazer how the participant’s eye features correspond to screen locations.

The calibration plugin is:

```js
webgazerCalibrate
```

A basic calibration trial:

```js
const calibration = {
  type: webgazerCalibrate,
  calibration_points: [
    [25, 25],
    [75, 25],
    [50, 50],
    [25, 75],
    [75, 75]
  ],
  repetitions_per_point: 2,
  randomize_calibration_order: true
};
```

The points are written as percentages of screen width and height.

For example:

```js
[25, 25]
```

means:

```text
25% from the left side of the screen
25% from the top of the screen
```

And:

```js
[50, 50]
```

means:

```text
center of the screen
```

---

### Step 8: Calibration Instructions

The calibration plugin does not include instructions, so instructions should be added before calibration.

```js
const calibration_instructions = {
  type: htmlButtonResponse,
  stimulus: `
    <p>Now we will calibrate the eye tracker.</p>
    <p>You will see dots appear on the screen.</p>
    <p>Please look at each dot and click on it.</p>
  `,
  choices: ["Got it"]
};
```

The sequence is:

```text
calibration instructions
↓
calibration trial
```

---

### Step 9: Validation

Validation checks how accurate the calibration is.

The validation plugin is:

```js
webgazerValidate
```

Example:

```js
const validation = {
  type: webgazerValidate,
  validation_points: [
    [25, 25],
    [75, 25],
    [50, 50],
    [25, 75],
    [75, 75]
  ],
  roi_radius: 200,
  time_to_saccade: 1000,
  validation_duration: 2000,
  data: {
    task: "validate"
  }
};
```

The validation trial collects gaze samples and compares them with known validation points.

Validation data include raw gaze data, average offset, percentage of samples within the region of interest, and sampling rate. 

---

### Step 10: Understanding `roi_radius`

`roi_radius` means the radius of the acceptable area around each validation point.

For example:

```js
roi_radius: 200
```

means:

```text
draw an invisible circle around each validation point
with a radius of 200 pixels
```

If gaze samples fall inside this circle, they count as being close enough.

The validation result includes:

```text
percent_in_roi
```

This tells us what percentage of gaze samples were inside the acceptable area.

---

### Step 11: Recalibration

If validation accuracy is too low, the experiment can ask the participant to recalibrate.

Example:

```js
const recalibrate_instructions = {
  type: htmlButtonResponse,
  stimulus: `
    <p>The calibration accuracy is lower than expected.</p>
    <p>Let's try calibrating one more time.</p>
    <p>Please look at each dot and click on it carefully.</p>
  `,
  choices: ["OK"]
};
```

Then create a conditional timeline:

```js
const recalibrate = {
  timeline: [
    recalibrate_instructions,
    calibration,
    validation_instructions,
    validation
  ],
  conditional_function: function() {
    const validation_data = jsPsych.data
      .get()
      .filter({ task: "validate" })
      .last(1)
      .values()[0];

    return validation_data.percent_in_roi.some(function(x) {
      const minimum_percent_acceptable = 50;
      return x < minimum_percent_acceptable;
    });
  },
  data: {
    phase: "recalibration"
  }
};
```

This means:

```text
look at the most recent validation data
↓
check percent_in_roi
↓
if any point is below 50%
↓
run recalibration
```

---

### Step 12: Add Eye Tracking to a Trial

To collect eye-tracking data during a trial, add the WebGazer extension to that trial.

Example:

```js
const trial = {
  type: imageKeyboardResponse,
  stimulus: "img/blue.png",
  choices: "NO_KEYS",
  trial_duration: 2000,
  extensions: [
    {
      type: webgazerExtension,
      params: {
        targets: ["#jspsych-image-keyboard-response-stimulus"]
      }
    }
  ]
};
```

This means:

```text
start the trial
↓
turn on WebGazer tracking
↓
record gaze data during the trial
↓
save gaze data into the trial data
```

---

### Step 13: Understanding `targets`

The `targets` parameter tells jsPsych which screen object should be recorded as a target area.

```js
params: {
  targets: ["#jspsych-image-keyboard-response-stimulus"]
}
```

This is a CSS selector.

It refers to the image stimulus element created by the `imageKeyboardResponse` plugin.

The extension records the position and size of that element.

The resulting data are stored in:

```text
webgazer_targets
```

This is useful because we can later compare gaze positions with the image boundaries.

For example:

```text
Was the participant looking inside the target image?
Was the gaze point outside the image?
When did the gaze enter the target area?
How long did gaze remain inside the target area?
```

---

### Step 14: Gaze Data Structure

Eye-tracking data are stored in the trial data under:

```text
webgazer_data
```

`webgazer_data` is an array of gaze samples. Each sample has `x`, `y`, and `t` properties. 

Example:

```js
webgazer_data: [
  { x: 1065, y: 437, t: 39 },
  { x: 943, y: 377, t: 79 },
  { x: 835, y: 332, t: 110 }
]
```

This means:

```text
x = estimated horizontal gaze position in pixels
y = estimated vertical gaze position in pixels
t = time in milliseconds since the start of the trial
```

So:

```js
{ x: 1065, y: 437, t: 39 }
```

means:

```text
39 ms after the trial started,
the estimated gaze position was x = 1065, y = 437
```

---

### Step 15: Target Data Structure

Target information is stored in:

```text
webgazer_targets
```

Example:

```js
webgazer_targets: {
  "#jspsych-image-keyboard-response-stimulus": {
    x: 490,
    y: 135,
    height: 300,
    width: 300,
    top: 135,
    bottom: 435,
    left: 490,
    right: 790
  }
}
```

This gives the screen boundaries of the target image.

For example:

```text
left = 490
right = 790
top = 135
bottom = 435
```

A gaze point is inside the target if:

```text
x is between left and right
and
y is between top and bottom
```

So if the gaze point is:

```js
{ x: 606, y: 221 }
```

then:

```text
606 is between 490 and 790
221 is between 135 and 435
```

This gaze point is inside the image.

---

### Complete npm + Vite Example

```js
import { initJsPsych } from "jspsych";

import preload from "@jspsych/plugin-preload";
import htmlButtonResponse from "@jspsych/plugin-html-button-response";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import imageKeyboardResponse from "@jspsych/plugin-image-keyboard-response";

import webgazerInitCamera from "@jspsych/plugin-webgazer-init-camera";
import webgazerCalibrate from "@jspsych/plugin-webgazer-calibrate";
import webgazerValidate from "@jspsych/plugin-webgazer-validate";
import webgazerExtension from "@jspsych/extension-webgazer";

import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  extensions: [
    {
      type: webgazerExtension
    }
  ],
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const preload_trial = {
  type: preload,
  images: ["img/blue.png"]
};

const camera_instructions = {
  type: htmlButtonResponse,
  stimulus: `
    <p>In this experiment, we will use your webcam for eye tracking.</p>
    <p>You will be asked to allow camera access on the next screen.</p>
    <p>If you do not want to allow camera access, you cannot participate in this experiment.</p>
    <p>It may take a few seconds for the camera to initialize.</p>
  `,
  choices: ["Got it"]
};

const init_camera = {
  type: webgazerInitCamera
};

const calibration_instructions = {
  type: htmlButtonResponse,
  stimulus: `
    <p>Now we will calibrate the eye tracker.</p>
    <p>You will see dots appear on the screen.</p>
    <p>Please look at each dot and click on it.</p>
  `,
  choices: ["Got it"]
};

const calibration = {
  type: webgazerCalibrate,
  calibration_points: [
    [25, 25],
    [75, 25],
    [50, 50],
    [25, 75],
    [75, 75]
  ],
  repetitions_per_point: 2,
  randomize_calibration_order: true
};

const validation_instructions = {
  type: htmlButtonResponse,
  stimulus: `
    <p>Now we will measure the accuracy of the calibration.</p>
    <p>Look at each dot as it appears on the screen.</p>
    <p><strong>You do not need to click on the dots this time.</strong></p>
  `,
  choices: ["Got it"],
  post_trial_gap: 1000
};

const validation = {
  type: webgazerValidate,
  validation_points: [
    [25, 25],
    [75, 25],
    [50, 50],
    [25, 75],
    [75, 75]
  ],
  roi_radius: 200,
  time_to_saccade: 1000,
  validation_duration: 2000,
  data: {
    task: "validate"
  }
};

const recalibrate_instructions = {
  type: htmlButtonResponse,
  stimulus: `
    <p>The calibration accuracy is lower than expected.</p>
    <p>Let's try calibrating one more time.</p>
    <p>On the next screen, please look at each dot and click on it carefully.</p>
  `,
  choices: ["OK"]
};

const recalibrate = {
  timeline: [
    recalibrate_instructions,
    calibration,
    validation_instructions,
    validation
  ],
  conditional_function: function() {
    const validation_data = jsPsych.data
      .get()
      .filter({ task: "validate" })
      .last(1)
      .values()[0];

    return validation_data.percent_in_roi.some(function(x) {
      const minimum_percent_acceptable = 50;
      return x < minimum_percent_acceptable;
    });
  },
  data: {
    phase: "recalibration"
  }
};

const calibration_done = {
  type: htmlButtonResponse,
  stimulus: `
    <p>Calibration is complete.</p>
    <p>Click OK to begin the eye-tracking trial.</p>
  `,
  choices: ["OK"]
};

const begin = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>The next screen will show an image.</p>
    <p>Please look at the image while eye-tracking data is collected.</p>
    <p>The trial will end automatically.</p>
    <p>Press any key to start.</p>
  `
};

const eye_tracking_trial = {
  type: imageKeyboardResponse,
  stimulus: "img/blue.png",
  choices: "NO_KEYS",
  trial_duration: 2000,
  extensions: [
    {
      type: webgazerExtension,
      params: {
        targets: ["#jspsych-image-keyboard-response-stimulus"]
      }
    }
  ]
};

const show_data = {
  type: htmlKeyboardResponse,
  stimulus: function() {
    const trial_data = jsPsych.data.getLastTrialData().values();
    const trial_json = JSON.stringify(trial_data, null, 2);

    return `
      <p style="margin-bottom:0px;"><strong>Trial data:</strong></p>
      <pre style="margin-top:0px;text-align:left;">${trial_json}</pre>
    `;
  },
  choices: "NO_KEYS"
};

jsPsych.run([
  preload_trial,
  camera_instructions,
  init_camera,
  calibration_instructions,
  calibration,
  validation_instructions,
  validation,
  recalibrate,
  calibration_done,
  begin,
  eye_tracking_trial,
  show_data
]);
```

---

### Suggested `index.html` for This Example

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>WebGazer Eye Tracking Experiment</title>

    <script src="https://cdn.jsdelivr.net/gh/jspsych/jspsych@jspsych@7.0.0/examples/js/webgazer/webgazer.js"></script>
  </head>

  <body>
    <script type="module" src="./webgazer_experiment.js"></script>
  </body>
</html>
```

---

### Data Quality Tips

Webcam-based eye tracking is less controlled than laboratory eye tracking.

Data quality depends on many factors.

Important practical tips:

```text
Use good lighting.
Ask participants to keep their head still.
Ask participants to close unnecessary software and browser windows.
Use calibration and validation before the main task.
Consider recalibration during longer experiments.
Check sampling rate during validation.
Use Chrome or a well-tested browser.
```

The tutorial emphasizes that camera quality, lighting, head movement, and device performance can affect data quality. :contentReference[oaicite:5]{index=5}

---

### Practical Meaning for My Research

For my research, WebGazer can be useful because it allows online collection of approximate gaze behavior.

It may help answer questions such as:

```text
Where do participants look during a critical part of the trial?
Do participants look at the target image?
When does gaze enter a target region?
How long does gaze remain in a region of interest?
Do gaze patterns differ across conditions?
```

However, WebGazer data should be interpreted carefully.

It is not the same as high-precision laboratory eye tracking.

A practical research workflow should include:

```text
pilot testing
calibration
validation
recalibration rules
data-quality checks
exclusion criteria
clear reporting of WebGazer limitations
```

---

### Common Mistakes

#### Mistake 1: Forgetting to Load `webgazer.js`

The WebGazer library must be loaded in `index.html`.

Without this line:

```html
<script src="https://cdn.jsdelivr.net/gh/jspsych/jspsych@jspsych@7.0.0/examples/js/webgazer/webgazer.js"></script>
```

the WebGazer extension will not work.

---

#### Mistake 2: Using CDN-style Plugin Names

Incorrect for npm + Vite:

```js
type: jsPsychWebgazerCalibrate
```

Correct for npm + Vite:

```js
type: webgazerCalibrate
```

---

#### Mistake 3: Initializing the Extension but Not Adding It to the Trial

This makes the extension available:

```js
const jsPsych = initJsPsych({
  extensions: [
    {
      type: webgazerExtension
    }
  ]
});
```

But gaze data are collected only when the extension is added to a trial:

```js
extensions: [
  {
    type: webgazerExtension,
    params: {
      targets: ["#jspsych-image-keyboard-response-stimulus"]
    }
  }
]
```

---

#### Mistake 4: Skipping Calibration or Validation

Calibration teaches WebGazer to estimate gaze.

Validation checks whether the calibration is good enough.

Skipping these steps may produce unreliable data.

---

### Summary

jsPsych supports webcam-based eye tracking through WebGazer.

The basic workflow is:

```text
load webgazer.js
↓
initialize jsPsych with WebGazer extension
↓
initialize camera
↓
calibrate
↓
validate
↓
recalibrate if needed
↓
run eye-tracking trials
↓
analyze webgazer_data and webgazer_targets
```

The most important data fields are:

```text
webgazer_data
=
estimated gaze samples with x, y, and t

webgazer_targets
=
screen boundaries of target objects
```

For my npm + Vite setup:

```text
Load webgazer.js in index.html.
Import jsPsych plugins and extension in experiment.js.
Use type: webgazerExtension, not jsPsychExtensionWebgazer.
Use type: webgazerCalibrate, not jsPsychWebgazerCalibrate.
Run the experiment with npm run dev.
```




---





## 15. Areas of Interest in WebGazer and Image Design in a visual world paradigm

### AOIs
In a visual world paradigm, participants usually see several pictures on the screen while listening to or reading a stimulus.

For example, each trial may contain four pictures:

```text
+-------------------+-------------------+
|                   |                   |
|   top-left        |   top-right       |
|                   |                   |
+-------------------+-------------------+
|                   |                   |
|   bottom-left     |   bottom-right    |
|                   |                   |
+-------------------+-------------------+
```

These four picture locations can be treated as **areas of interest**, or **AOIs**.

An AOI is a defined screen region that we use in eye-tracking analysis.

In simple terms:

```text
AOI = a meaningful area on the screen
```

For example:

```text
target AOI
competitor AOI
distractor 1 AOI
distractor 2 AOI
```

The main question is:

```text
Was the participant looking at the target, the competitor, or a distractor?
```

---

#### What WebGazer Records

WebGazer does not directly say:

```text
The participant looked at the target.
```

Instead, it records estimated gaze positions:

```js
webgazer_data: [
  { x: 520, y: 240, t: 35 },
  { x: 535, y: 260, t: 70 },
  { x: 820, y: 250, t: 105 }
]
```

Each gaze sample contains:

```text
x = horizontal screen position in pixels
y = vertical screen position in pixels
t = time since the start of the trial in milliseconds
```

So the analysis question becomes:

```text
Does this x/y point fall inside one of my AOIs?
```

---

#### How WebGazer Defines AOIs

In jsPsych, AOIs are usually defined through the WebGazer extension’s `targets` parameter.

For example:

```js
extensions: [
  {
    type: webgazerExtension,
    params: {
      targets: [
        "#target",
        "#competitor",
        "#distractor1",
        "#distractor2"
      ]
    }
  }
]
```

Each item in `targets` is a CSS selector.

For example:

```text
#target
```

means:

```text
the HTML element whose id is "target"
```

If the visual display contains:

```html
<img id="target" src="img/cat.png">
```

then WebGazer can record the screen position of that image.

The recorded target information is saved in:

```text
webgazer_targets
```

This contains the boundaries of each AOI:

```js
webgazer_targets: {
  "#target": {
    left: 200,
    right: 500,
    top: 100,
    bottom: 400,
    width: 300,
    height: 300
  }
}
```

A gaze point is inside this AOI if:

```text
x is between left and right
and
y is between top and bottom
```

---

#### Recommended Image Design: Four Separate Images

For a visual world paradigm, it is usually better to design each trial as **four separate image elements**, not one large combined image.

Recommended design:

```text
one picture = one HTML element = one AOI
```

For example:

```js
const visual_world_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <div class="vw-grid">
      <img id="target" class="vw-img" src="img/cat.png">
      <img id="competitor" class="vw-img" src="img/dog.png">
      <img id="distractor1" class="vw-img" src="img/book.png">
      <img id="distractor2" class="vw-img" src="img/chair.png">
    </div>
  `,
  choices: "NO_KEYS",
  trial_duration: 4000,
  extensions: [
    {
      type: webgazerExtension,
      params: {
        targets: [
          "#target",
          "#competitor",
          "#distractor1",
          "#distractor2"
        ]
      }
    }
  ],
  data: {
    task: "visual_world",
    target_position: "top-left",
    competitor_position: "top-right",
    distractor1_position: "bottom-left",
    distractor2_position: "bottom-right"
  }
};
```

The corresponding CSS can define the four-picture layout:

```css
.vw-grid {
  display: grid;
  grid-template-columns: 300px 300px;
  grid-template-rows: 300px 300px;
  gap: 80px;
  justify-content: center;
  align-content: center;
  height: 90vh;
}

.vw-img {
  width: 300px;
  height: 300px;
  object-fit: contain;
}
```

This layout creates a stable 2 × 2 visual world display.

```text
top-left      top-right

bottom-left   bottom-right
```

---

#### Why Four Separate Images Are Better

Using four separate images has several advantages.

First, WebGazer can record the boundary of each picture separately.

```text
#target
#competitor
#distractor1
#distractor2
```

Second, it is easier to randomize picture positions.

For example:

```text
Trial 1:
target = top-left

Trial 2:
target = bottom-right

Trial 3:
target = top-right
```

Third, the AOI boundaries are based on the actual screen position of each image element.

This is useful because participants may have different:

```text
screen sizes
browser window sizes
display resolutions
zoom settings
```

So instead of manually calculating pixel coordinates for every participant, jsPsych records the actual displayed position of each image.

---

#### Less Recommended Design: One Large Combined Image

Another possible design is to create one large image that already contains four pictures.

For example:

```text
img/trial_01_display.png
```

The image itself contains:

```text
top-left picture
top-right picture
bottom-left picture
bottom-right picture
```

Then the trial might look like this:

```js
const visual_world_trial = {
  type: imageKeyboardResponse,
  stimulus: "img/trial_01_display.png",
  choices: "NO_KEYS",
  trial_duration: 4000,
  extensions: [
    {
      type: webgazerExtension,
      params: {
        targets: ["#jspsych-image-keyboard-response-stimulus"]
      }
    }
  ]
};
```

This works, but WebGazer records only the boundary of the whole image.

```text
whole display image = one target
```

It does not automatically know where the four internal pictures are.

So you would need to divide the whole image into four AOIs yourself.

Example:

```js
function createQuadrantAOIs(wholeImage) {
  return {
    top_left: {
      left: wholeImage.left,
      right: wholeImage.left + wholeImage.width / 2,
      top: wholeImage.top,
      bottom: wholeImage.top + wholeImage.height / 2
    },
    top_right: {
      left: wholeImage.left + wholeImage.width / 2,
      right: wholeImage.right,
      top: wholeImage.top,
      bottom: wholeImage.top + wholeImage.height / 2
    },
    bottom_left: {
      left: wholeImage.left,
      right: wholeImage.left + wholeImage.width / 2,
      top: wholeImage.top + wholeImage.height / 2,
      bottom: wholeImage.bottom
    },
    bottom_right: {
      left: wholeImage.left + wholeImage.width / 2,
      right: wholeImage.right,
      top: wholeImage.top + wholeImage.height / 2,
      bottom: wholeImage.bottom
    }
  };
}
```

This method is possible, but it is less convenient.

It requires more careful stimulus preparation because the four pictures must be placed exactly in the expected quadrants.

---

#### Practical Recommendation

For my visual world experiments, the recommended design is:

```text
Use four separate image files.
Display them as four separate HTML image elements.
Give each image a clear id.
Pass those ids to WebGazer as targets.
```

For example:

```html
<img id="target">
<img id="competitor">
<img id="distractor1">
<img id="distractor2">
```

Then:

```js
params: {
  targets: [
    "#target",
    "#competitor",
    "#distractor1",
    "#distractor2"
  ]
}
```

This gives a clean connection between experimental design and eye-tracking analysis.

```text
experimental role
↓
HTML id
↓
WebGazer target
↓
AOI in analysis
```

---

#### Important Design Principle

When designing images for WebGazer, I should not only think about what the participant sees.

I should also think about what jsPsych can identify as separate screen objects.

Good design:

```text
four pictures shown separately
four HTML elements
four WebGazer targets
four AOIs
```

Less ideal design:

```text
one large picture containing four images
one HTML element
one WebGazer target
manual AOI division needed
```

Therefore, for a visual world paradigm, four separate picture elements are usually better than one combined image.

---

#### Example: Full Visual World Trial

```js
const visual_world_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <div class="vw-grid">
      <img id="top-left" class="vw-img" src="img/cat.png">
      <img id="top-right" class="vw-img" src="img/dog.png">
      <img id="bottom-left" class="vw-img" src="img/book.png">
      <img id="bottom-right" class="vw-img" src="img/chair.png">
    </div>
  `,
  choices: "NO_KEYS",
  trial_duration: 4000,
  extensions: [
    {
      type: webgazerExtension,
      params: {
        targets: [
          "#top-left",
          "#top-right",
          "#bottom-left",
          "#bottom-right"
        ]
      }
    }
  ],
  data: {
    task: "visual_world",
    top_left_role: "target",
    top_right_role: "competitor",
    bottom_left_role: "distractor",
    bottom_right_role: "distractor"
  }
};
```

This design records AOIs by screen position:

```text
#top-left
#top-right
#bottom-left
#bottom-right
```

and records experimental roles in the data:

```text
top_left_role = target
top_right_role = competitor
bottom_left_role = distractor
bottom_right_role = distractor
```

This is useful because the same physical quadrant may have different roles in different trials.

For example:

```text
Trial 1:
top-left = target

Trial 2:
top-left = competitor

Trial 3:
top-left = distractor
```

So in the analysis, I can connect:

```text
gaze position
+
AOI/quadrant
+
experimental role
```

---

#### Summary

In WebGazer, AOIs are usually defined by HTML elements passed to the WebGazer extension as `targets`.

For a visual world paradigm, the best design is usually:

```text
four separate images
+
four HTML ids
+
four WebGazer targets
```

Example:

```js
params: {
  targets: [
    "#top-left",
    "#top-right",
    "#bottom-left",
    "#bottom-right"
  ]
}
```

The gaze data provide:

```text
x, y, t
```

The target data provide:

```text
left, right, top, bottom
```

Then analysis determines whether each gaze point falls inside each AOI.

The most important design rule is:

```text
Design the visual display so that each AOI is a separate, identifiable HTML element.
```



---



## 16. Building Surveys in jsPsych
jsPsych provides several ways to build surveys.

A survey can be used to collect information such as:

```text
participant background
language history
ratings
judgments
comments
demographic information
post-experiment feedback
```

The tutorial explains that jsPsych has several survey-related plugins, and the best choice depends on how much flexibility you need. :contentReference[oaicite:0]{index=0}

---

#### Important Note for My Computer Setup

My jsPsych projects use **npm + Vite**, so I should use import statements.

For example:

```js
import { initJsPsych } from "jspsych";
import surveyText from "@jspsych/plugin-survey-text";
import surveyLikert from "@jspsych/plugin-survey-likert";
import surveyMultiChoice from "@jspsych/plugin-survey-multi-choice";
import surveyMultiSelect from "@jspsych/plugin-survey-multi-select";
import surveyHtmlForm from "@jspsych/plugin-survey-html-form";
import survey from "@jspsych/plugin-survey";
import "jspsych/css/jspsych.css";
```

So in my code, I should write:

```js
type: surveyText
```

not:

```js
type: jsPsychSurveyText
```

And I should write:

```js
type: survey
```

not:

```js
type: jsPsychSurvey
```

---

### Choosing a Survey Plugin

jsPsych has several survey-related plugins.

They differ in flexibility and complexity.

The main options are:

```text
survey-* plugins
survey-html-form plugin
survey plugin
```

---

#### `survey-*` Plugins

The `survey-*` plugins include:

```text
survey-text
survey-likert
survey-multi-choice
survey-multi-select
```

These are simpler survey plugins.

They are useful when:

```text
you only need one question type
you only need one page per trial
you want easy parameterized questions
you want to use timeline variables
you want to insert survey questions into repeated trial procedures
```

For example, `survey-text` is good for open text responses.

```js
import { initJsPsych } from "jspsych";
import surveyText from "@jspsych/plugin-survey-text";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const text_survey = {
  type: surveyText,
  questions: [
    {
      prompt: "What strategy did you use in this task?",
      name: "strategy",
      required: true
    }
  ]
};

jsPsych.run([text_survey]);
```

---

#### `survey-html-form` Plugin

The `survey-html-form` plugin allows you to write your own HTML form.

This is useful when:

```text
you want different question types on the same page
you want full control over layout
you are comfortable writing HTML
you need more flexibility than survey-* plugins
```

Example:

```js
import { initJsPsych } from "jspsych";
import surveyHtmlForm from "@jspsych/plugin-survey-html-form";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const form_trial = {
  type: surveyHtmlForm,
  html: `
    <p>Participant Information</p>

    <p>
      Age:
      <input name="age" type="number" min="0" max="120" required>
    </p>

    <p>
      Native language:
      <input name="native_language" type="text" required>
    </p>

    <p>
      <label>
        <input name="english_major" type="checkbox">
        I am an English major.
      </label>
    </p>
  `,
  button_label: "Continue"
};

jsPsych.run([form_trial]);
```

This plugin is flexible because the researcher writes the HTML directly.

---

#### `survey` Plugin

The `survey` plugin is the most powerful survey option.

It is based on **SurveyJS**, an external survey-building library.

It can support:

```text
multiple pages
different question types on the same page
response validation
conditional question display
navigation buttons
progress bars
dynamic text
"other" options
"none" options
"select all" options
```

However, it is more complex than the simpler `survey-*` plugins.

The tutorial notes that the jsPsych `survey` plugin is a wrapper around SurveyJS, so it does not follow exactly the same conventions as many other jsPsych plugins. :contentReference[oaicite:1]{index=1}

Use the `survey` plugin when you need a more complex questionnaire.

---

### Practical Rule for Choosing

A useful rule is:

```text
Simple repeated question
→ use survey-text, survey-likert, survey-multi-choice, or survey-multi-select

Custom HTML layout
→ use survey-html-form

Complex multi-page survey
→ use survey plugin
```

For many experiments, the simpler `survey-*` plugins are enough.

For a full language-background questionnaire, the `survey` plugin may be better.

---

### Creating a Survey with JSON

The `survey` plugin uses SurveyJS.

One common way to define a survey is with a JSON-compatible JavaScript object.

The minimum structure is:

```js
const survey_json = {
  elements: [
    {
      type: "text",
      name: "example",
      title: "Enter some text in the box below!"
    }
  ]
};
```

Here:

```text
elements
=
questions shown on the survey page

type
=
question type

name
=
variable name used in the data

title
=
question prompt shown to the participant
```

Then use this object in a jsPsych survey trial:

```js
const survey_trial = {
  type: survey,
  survey_json: survey_json
};
```

---

### Complete Example: Single Text Question with `survey`

```js
import { initJsPsych } from "jspsych";
import survey from "@jspsych/plugin-survey";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const survey_json = {
  elements: [
    {
      type: "text",
      name: "comment",
      title: "Please write one comment about the experiment:"
    }
  ]
};

const survey_trial = {
  type: survey,
  survey_json: survey_json
};

jsPsych.run([survey_trial]);
```

This creates one survey page with one text-entry question.

---

### Important: `name` Is Important for Data

In a SurveyJS question, the `name` property is very important.

For example:

```js
{
  type: "text",
  name: "comment",
  title: "Please write one comment about the experiment:"
}
```

The participant sees:

```text
Please write one comment about the experiment:
```

But the data use:

```text
comment
```

So if the participant writes:

```text
The task was easy.
```

the data may contain something like:

```json
{
  "comment": "The task was easy."
}
```

Therefore, every question should have a clear and meaningful `name`.

---

### JSON vs JavaScript Object

The tutorial uses the term `survey_json`.

However, in jsPsych code, we usually write a JavaScript object:

```js
const survey_json = {
  elements: [
    {
      type: "text",
      name: "example",
      title: "Enter some text."
    }
  ]
};
```

This is JSON-compatible, but it is not a JSON string.

Do not write it like this:

```js
const survey_json = "{ elements: [...] }";
```

Instead, write it as an object.

---

### Multiple Questions on One Page

You can put multiple questions inside the `elements` array.

```js
const survey_json = {
  elements: [
    {
      type: "text",
      name: "age",
      title: "How old are you?",
      inputType: "number",
      min: 0,
      max: 120,
      isRequired: true
    },
    {
      type: "text",
      name: "native_language",
      title: "What is your native language?",
      isRequired: true
    },
    {
      type: "radiogroup",
      name: "gender",
      title: "What is your gender?",
      choices: ["Female", "Male", "Other", "Prefer not to say"]
    }
  ]
};
```

This creates a survey page with several questions.

---

### Complete Example: Background Survey

```js
import { initJsPsych } from "jspsych";
import survey from "@jspsych/plugin-survey";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const background_survey_json = {
  title: "Background Information",
  completeText: "Continue",
  elements: [
    {
      type: "text",
      name: "age",
      title: "How old are you?",
      inputType: "number",
      min: 0,
      max: 120,
      isRequired: true
    },
    {
      type: "text",
      name: "native_language",
      title: "What is your native language?",
      isRequired: true
    },
    {
      type: "radiogroup",
      name: "gender",
      title: "What is your gender?",
      choices: ["Female", "Male", "Other", "Prefer not to say"]
    }
  ]
};

const background_survey = {
  type: survey,
  survey_json: background_survey_json
};

jsPsych.run([background_survey]);
```

---

### Multiple Pages

If a survey has more than one page, use `pages`.

Each page has its own `elements`.

```js
const survey_json = {
  pages: [
    {
      name: "page_1",
      title: "Your Name",
      elements: [
        {
          type: "text",
          name: "first_name",
          title: "Enter your first name:"
        },
        {
          type: "text",
          name: "last_name",
          title: "Enter your last name:"
        }
      ]
    },
    {
      name: "page_2",
      title: "Personal Information",
      elements: [
        {
          type: "text",
          name: "location",
          title: "Where do you live?"
        },
        {
          type: "text",
          name: "occupation",
          title: "What is your occupation?"
        },
        {
          type: "text",
          name: "age",
          title: "How old are you?",
          inputType: "number",
          min: 0,
          max: 120
        }
      ]
    }
  ]
};
```

The structure is:

```text
survey
├── page 1
│   ├── question 1
│   └── question 2
└── page 2
    ├── question 3
    ├── question 4
    └── question 5
```

---

### Survey-level Options

Survey-level options control the survey as a whole.

Examples include:

```text
title
completeText
pageNextText
pagePrevText
requiredText
showQuestionNumbers
```

Example:

```js
const survey_json = {
  title: "Language Background Survey",
  completeText: "Submit",
  pageNextText: "Next",
  pagePrevText: "Back",
  requiredText: "[Required]",
  showQuestionNumbers: "on",
  pages: [
    {
      name: "page_1",
      title: "Basic Information",
      elements: [
        {
          type: "text",
          name: "age",
          title: "How old are you?",
          inputType: "number",
          isRequired: true
        }
      ]
    }
  ]
};
```

These options are useful for making the survey more participant-friendly.

---

### Creating Surveys with JavaScript Functions

The `survey` plugin can also create or modify a survey using JavaScript.

This is done with:

```js
survey_function
```

The function receives a SurveyJS survey object.

Example:

```js
const survey_function = function(survey) {
  const page = survey.addNewPage("page1");

  const text_question = page.addNewQuestion("text", "example");
  text_question.title = "Enter some text in the box below!";
};
```

Then use it in a trial:

```js
const survey_trial = {
  type: survey,
  survey_function: survey_function
};
```

---

### Complete Example: Creating a Survey with `survey_function`

```js
import { initJsPsych } from "jspsych";
import survey from "@jspsych/plugin-survey";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const survey_function = function(survey_object) {
  const page = survey_object.addNewPage("page1");

  const text_question = page.addNewQuestion("text", "example");
  text_question.title = "Enter some text in the box below!";
};

const survey_trial = {
  type: survey,
  survey_function: survey_function
};

jsPsych.run([survey_trial]);
```

This creates the survey with JavaScript rather than a JSON object.

---

### When to Use `survey_function`

Use `survey_function` when the survey needs to be dynamic.

For example:

```text
change a question based on an earlier response
insert a participant’s previous answer into a later question
create many similar questions programmatically
add custom event functions
modify survey content right before it starts
```

If the survey is fixed and simple, `survey_json` is usually easier.

---

### Combining `survey_json` and `survey_function`

You can define most of the survey using `survey_json`, and then modify one part with `survey_function`.

This is useful when most of the survey is fixed, but one question depends on earlier data.

Example situation:

```text
participant chooses a favorite color
↓
later survey asks:
Earlier you chose BLUE. Do you still like that color?
```

---

### Example: Dynamic Question Based on Earlier Response

```js
import { initJsPsych } from "jspsych";
import htmlButtonResponse from "@jspsych/plugin-html-button-response";
import survey from "@jspsych/plugin-survey";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const color_choices = [
  "red",
  "green",
  "blue",
  "yellow",
  "pink",
  "orange",
  "purple"
];

const select_color_trial = {
  type: htmlButtonResponse,
  stimulus: "<p>Which of these is your favorite color?</p>",
  choices: color_choices,
  data: {
    trial_id: "color_trial"
  }
};

const color_survey_json = {
  elements: [
    {
      type: "boolean",
      renderAs: "radio",
      name: "color_confirmation",
      title: ""
    }
  ]
};

const color_survey_function = function(survey_object) {
  const color_choice_index = jsPsych.data
    .get()
    .filter({ trial_id: "color_trial" })
    .values()[0].response;

  const color_choice = color_choices[color_choice_index];

  const color_confirmation_question =
    survey_object.getQuestionByName("color_confirmation");

  color_confirmation_question.title = `
    Earlier you chose ${color_choice.toUpperCase()}. Do you still like that color?
  `;
};

const color_survey_trial = {
  type: survey,
  survey_json: color_survey_json,
  survey_function: color_survey_function
};

jsPsych.run([
  select_color_trial,
  color_survey_trial
]);
```

The logic is:

```text
participant chooses a color
↓
jsPsych stores button response
↓
survey_function reads earlier response
↓
survey question title is updated dynamically
```

---

### Creating Dynamic Surveys with JSON

Even though `survey_json` cannot contain JavaScript functions, SurveyJS supports some dynamic behavior inside JSON.

For example, within the same survey, you can use:

```text
conditional visibility
dynamic text
default values
response validation
```

This is useful when the dynamic behavior depends on answers inside the same survey.

For example:

```text
Question 2 appears only if the participant answered "Yes" to Question 1.
```

But if the survey depends on information from earlier jsPsych trials, use `survey_function`.

---

### Programmatically Creating Many Similar Questions

Sometimes a survey contains many questions with the same format.

Instead of writing them one by one, you can use a loop.

Example:

```js
const survey_function = function(survey_object) {
  const questions = [
    {
      title: "How natural was Sentence 1?",
      name: "sentence_1"
    },
    {
      title: "How natural was Sentence 2?",
      name: "sentence_2"
    },
    {
      title: "How natural was Sentence 3?",
      name: "sentence_3"
    }
  ];

  const page = survey_object.addNewPage("ratings");

  for (let i = 0; i < questions.length; i++) {
    const q = page.addNewQuestion("text", questions[i].name);
    q.title = questions[i].title;
    q.inputType = "range";
    q.min = 0;
    q.max = 100;
    q.step = 10;
    q.defaultValue = 50;
    q.isRequired = true;
  }
};
```

This is useful because the repeated structure is written only once.

---

### Matrix Questions for Repeated Response Options

If several questions use the same response scale, a matrix question may be better.

For example, for Likert-style ratings:

```js
const survey_json = {
  elements: [
    {
      type: "matrix",
      name: "sentence_ratings",
      title: "Please rate the following sentences.",
      columns: [
        "1 Very unnatural",
        "2",
        "3",
        "4",
        "5 Very natural"
      ],
      rows: [
        "Sentence 1",
        "Sentence 2",
        "Sentence 3"
      ],
      isRequired: true
    }
  ]
};
```

This creates a table:

```text
                1   2   3   4   5
Sentence 1      ○   ○   ○   ○   ○
Sentence 2      ○   ○   ○   ○   ○
Sentence 3      ○   ○   ○   ○   ○
```

This can be useful for language judgment tasks.

---

### Using Timeline Variables with Surveys

The tutorial notes that the full `survey` plugin is not always ideal with timeline variables, because everything is nested inside `survey_json`. :contentReference[oaicite:2]{index=2}

For simple repeated questions, it is often easier to use a `survey-*` plugin.

For example, if each trial asks one text question, use `surveyText`.

```js
const word_trials = {
  timeline: [
    {
      type: surveyText,
      questions: [
        {
          prompt: function() {
            return `Enter a word related to ${jsPsych.timelineVariable("word").toUpperCase()}:`;
          },
          name: "related_word"
        }
      ],
      data: {
        word: jsPsych.timelineVariable("word")
      }
    }
  ],
  timeline_variables: [
    { word: "cheese" },
    { word: "ring" },
    { word: "bat" },
    { word: "cow" }
  ]
};
```

This is simpler than creating a full SurveyJS survey for each word.

---

### Using a Function for `survey_json`

If you do want to use the full `survey` plugin with timeline variables, one method is to make `survey_json` a function.

```js
const word_trials = {
  timeline: [
    {
      type: survey,
      survey_json: function() {
        const word = jsPsych.evaluateTimelineVariable("word");

        return {
          elements: [
            {
              type: "text",
              name: "related_word",
              title: `Enter a word related to ${word.toUpperCase()}:`,
              autocomplete: "off"
            }
          ],
          completeText: "Next",
          focusFirstQuestionAutomatic: true
        };
      },
      data: {
        word: jsPsych.timelineVariable("word")
      }
    }
  ],
  timeline_variables: [
    { word: "cheese" },
    { word: "ring" },
    { word: "bat" },
    { word: "cow" }
  ]
};
```

Important correction:

```js
jsPsych.evaluateTimelineVariable("word")
```

not:

```js
jsPsych.evaluteTimelineVariable("word")
```

---

### Mobile Compatibility

SurveyJS has good mobile compatibility, but the HTML file should include a viewport meta tag.

In `index.html`, include:

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

A minimal `index.html` could be:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Survey Experiment</title>
  </head>

  <body>
    <script type="module" src="./survey_experiment.js"></script>
  </body>
</html>
```

This helps the survey display correctly on mobile devices.

---

### Complete Example: Language Background Survey

```js
import { initJsPsych } from "jspsych";
import survey from "@jspsych/plugin-survey";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const language_background_json = {
  title: "Language Background Survey",
  completeText: "Submit",
  pageNextText: "Next",
  pagePrevText: "Back",
  requiredText: "[Required]",
  pages: [
    {
      name: "basic_info",
      title: "Basic Information",
      elements: [
        {
          type: "text",
          name: "age",
          title: "How old are you?",
          inputType: "number",
          min: 0,
          max: 120,
          isRequired: true
        },
        {
          type: "radiogroup",
          name: "gender",
          title: "What is your gender?",
          choices: [
            "Female",
            "Male",
            "Other",
            "Prefer not to say"
          ]
        }
      ]
    },
    {
      name: "language_info",
      title: "Language Information",
      elements: [
        {
          type: "text",
          name: "native_language",
          title: "What is your native language?",
          isRequired: true
        },
        {
          type: "text",
          name: "other_languages",
          title: "What other languages do you know?"
        },
        {
          type: "matrix",
          name: "self_ratings",
          title: "Please rate your English ability.",
          columns: [
            "1 Very low",
            "2",
            "3",
            "4",
            "5 Very high"
          ],
          rows: [
            "Listening",
            "Speaking",
            "Reading",
            "Writing"
          ],
          isRequired: true
        }
      ]
    }
  ]
};

const language_background_survey = {
  type: survey,
  survey_json: language_background_json
};

jsPsych.run([language_background_survey]);
```

---

### Common Mistakes

#### Mistake 1: Using CDN Plugin Names

Incorrect for npm + Vite:

```js
type: jsPsychSurvey
```

Correct for npm + Vite:

```js
type: survey
```

---

#### Mistake 2: Forgetting to Import the Plugin

Incorrect:

```js
const survey_trial = {
  type: survey,
  survey_json: survey_json
};
```

without:

```js
import survey from "@jspsych/plugin-survey";
```

Correct:

```js
import survey from "@jspsych/plugin-survey";
```

---

#### Mistake 3: Forgetting `name`

Incorrect:

```js
{
  type: "text",
  title: "How old are you?"
}
```

Better:

```js
{
  type: "text",
  name: "age",
  title: "How old are you?"
}
```

The `name` field is important because it identifies the response in the data.

---

#### Mistake 4: Using the Full `survey` Plugin When a Simpler Plugin Is Enough

If you only need one text question, use:

```js
surveyText
```

instead of:

```js
survey
```

If you need a complex multi-page survey, use:

```js
survey
```

---

### Practical Learning Strategy

Start with the simpler survey plugins:

```text
survey-text
survey-likert
survey-multi-choice
survey-multi-select
```

Then learn:

```text
survey-html-form
```

Finally, learn the full:

```text
survey plugin
```

The full `survey` plugin is powerful, but it requires learning some SurveyJS concepts.

---

### Summary

jsPsych has several survey options.

Use:

```text
survey-* plugins
=
simple one-question-type surveys

survey-html-form
=
custom HTML form surveys

survey plugin
=
complex SurveyJS-based surveys
```

For npm + Vite, use imports:

```js
import survey from "@jspsych/plugin-survey";
import surveyText from "@jspsych/plugin-survey-text";
```

and use plugin names like:

```js
type: survey
type: surveyText
```

not CDN-style names:

```js
type: jsPsychSurvey
type: jsPsychSurveyText
```

The full `survey` plugin can be defined with:

```js
survey_json
```

or:

```js
survey_function
```

A practical rule:

```text
Fixed survey
→ use survey_json

Dynamic survey based on earlier responses
→ use survey_function

Simple repeated question
→ use a survey-* plugin
```






---




## 17. Exclude Participants Based on Browser Features

Online participants may use different browsers, devices, and screen sizes.

For some experiments, this may create problems.

For example, an experiment may require:

```text
a large enough screen
keyboard input
audio support
video support
fullscreen support
a webcam
a desktop or laptop computer
```

If a participant’s browser or device does not support the required features, the experiment may not work properly.

So jsPsych provides a way to check browser features before the main experiment begins.

---

#### Important Version Note

In older versions of jsPsych, browser-based exclusion could be set with the `exclusions` parameter inside `initJsPsych()`.

However, that older approach is now deprecated.

It was removed in jsPsych v8.

Since I am using jsPsych v8 with npm + Vite, I should use the **browser-check plugin** instead.

So I should not use:

```js
const jsPsych = initJsPsych({
  exclusions: {
    // old method
  }
});
```

Instead, I should use a browser-check trial:

```js
const browser_check = {
  type: browserCheck
};
```

---

### Basic Idea

The browser-check plugin can do two things:

```text
record browser and device features
exclude participants who do not meet requirements
```

The basic logic is:

```text
participant opens experiment
↓
browser-check trial runs
↓
jsPsych checks browser/device features
↓
if requirements are met, participant continues
↓
if requirements are not met, participant is excluded
```

This check should usually happen near the beginning of the experiment.

---

### Important Note for My Computer Setup

Because I use npm + Vite, I need to import the browser-check plugin.

If it is not installed yet, install it first:

```bash
npm install @jspsych/plugin-browser-check
```

Then import it in the JavaScript file:

```js
import browserCheck from "@jspsych/plugin-browser-check";
```

A typical file begins like this:

```js
import { initJsPsych } from "jspsych";
import browserCheck from "@jspsych/plugin-browser-check";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";
```

Then use:

```js
type: browserCheck
```

not:

```js
type: jsPsychBrowserCheck
```

---

### Basic Browser-check Trial

A simple browser-check trial can record browser information.

```js
const browser_check = {
  type: browserCheck
};
```

Then add it to the timeline before the main experiment:

```js
jsPsych.run([
  browser_check,
  welcome,
  main_task
]);
```

This means:

```text
first check browser/device information
↓
then continue to the experiment
```

---

### Complete Basic Example

```js
import { initJsPsych } from "jspsych";
import browserCheck from "@jspsych/plugin-browser-check";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const browser_check = {
  type: browserCheck
};

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>Your browser has passed the initial check.</p>
    <p>Press any key to continue.</p>
  `
};

jsPsych.run([
  browser_check,
  welcome
]);
```

---

### Why Browser Checks Matter

Browser checks are useful because online experiments are less controlled than lab experiments.

Participants may use:

```text
Chrome
Firefox
Safari
Edge
mobile browsers
tablets
small laptop screens
external monitors
old browsers
```

Some of these may not be suitable for a particular experiment.

For example, a visual world eye-tracking experiment may require:

```text
webcam access
stable screen size
good browser support
desktop or laptop use
```

A reaction-time task may require:

```text
keyboard input
low display delay
no mobile touchscreen response
```

A fullscreen visual task may require:

```text
fullscreen support
sufficient screen size
desktop browser
```

---

### Example: Require a Minimum Screen Width

Suppose an experiment needs enough horizontal space to show four pictures.

You may want to exclude participants whose screen is too narrow.

A browser-check trial can be used for that purpose.

A conceptual example:

```js
const browser_check = {
  type: browserCheck,
  minimum_width: 1000
};
```

The idea is:

```text
if screen/browser width is at least 1000 pixels
↓
continue

if screen/browser width is smaller than 1000 pixels
↓
exclude participant
```

For visual experiments, screen size is important because the layout may change on small displays.

---

### Example: Require a Minimum Screen Height

A visual world display may also require enough vertical space.

For example:

```js
const browser_check = {
  type: browserCheck,
  minimum_width: 1000,
  minimum_height: 700
};
```

This means:

```text
participant must have enough width
and
participant must have enough height
```

This can help ensure that the four-picture layout is visible and stable.

---

### Example: Exclude Mobile Participants

For keyboard-response experiments, mobile devices may be inappropriate.

A conceptual example:

```js
const browser_check = {
  type: browserCheck,
  inclusion_function: function(data) {
    return data.mobile === false;
  },
  exclusion_message: function(data) {
    return `
      <p>This experiment must be completed on a desktop or laptop computer.</p>
      <p>Please do not use a mobile phone or tablet.</p>
    `;
  }
};
```

The logic is:

```text
if participant is not using a mobile device
↓
continue

if participant is using a mobile device
↓
show exclusion message
```

---

### Example: Custom Inclusion Function

The most flexible approach is to use an inclusion function.

The inclusion function checks the browser data and returns either:

```text
true = participant can continue
false = participant should be excluded
```

Example:

```js
const browser_check = {
  type: browserCheck,
  inclusion_function: function(data) {
    if (data.width < 1000) {
      return false;
    }

    if (data.height < 700) {
      return false;
    }

    if (data.mobile) {
      return false;
    }

    return true;
  },
  exclusion_message: function(data) {
    return `
      <p>Sorry, your device does not meet the requirements for this experiment.</p>
      <p>Please use a desktop or laptop computer with a larger screen.</p>
    `;
  }
};
```

This means:

```text
exclude if width is too small
exclude if height is too small
exclude if device is mobile
otherwise allow participant to continue
```

---

### Complete Example with Browser Exclusion

```js
import { initJsPsych } from "jspsych";
import browserCheck from "@jspsych/plugin-browser-check";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const browser_check = {
  type: browserCheck,
  inclusion_function: function(data) {
    const screen_is_wide_enough = data.width >= 1000;
    const screen_is_tall_enough = data.height >= 700;
    const is_not_mobile = data.mobile === false;

    return screen_is_wide_enough && screen_is_tall_enough && is_not_mobile;
  },
  exclusion_message: function(data) {
    return `
      <p>Sorry, your device does not meet the requirements for this experiment.</p>
      <p>This experiment requires:</p>
      <ul>
        <li>a desktop or laptop computer</li>
        <li>a browser window at least 1000 pixels wide</li>
        <li>a browser window at least 700 pixels tall</li>
      </ul>
      <p>Please try again using a suitable device.</p>
    `;
  }
};

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Your browser meets the requirements.</p>
    <p>Press any key to begin the experiment.</p>
  `
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is the main experiment.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

jsPsych.run([
  browser_check,
  welcome,
  trial
]);
```

---

### Browser Check for Visual World Experiments

For a visual world paradigm, browser checking is especially useful.

A four-picture display needs enough space.

For example:

```text
top-left picture      top-right picture

bottom-left picture   bottom-right picture
```

If the screen is too small, the pictures may:

```text
become too small
move to unexpected positions
overlap
require scrolling
produce unstable AOIs
```

This matters for WebGazer because AOIs are based on screen positions.

So for a visual world WebGazer experiment, I may want to require:

```text
desktop or laptop
minimum browser width
minimum browser height
webcam availability
fullscreen support if needed
Chrome or Firefox if Safari causes problems
```

A practical beginner check might be:

```js
const browser_check = {
  type: browserCheck,
  inclusion_function: function(data) {
    return (
      data.mobile === false &&
      data.width >= 1000 &&
      data.height >= 700
    );
  },
  exclusion_message: function() {
    return `
      <p>This experiment must be completed on a desktop or laptop computer.</p>
      <p>Please use a browser window at least 1000 pixels wide and 700 pixels tall.</p>
    `;
  }
};
```

---

### Browser Check and WebGazer

For WebGazer experiments, browser and device checks are important because eye tracking depends on:

```text
camera access
browser compatibility
screen size
computing power
participant not using a mobile phone
```

Browser-check does not replace calibration and validation.

Instead, it happens before them.

The workflow is:

```text
browser check
↓
camera instructions
↓
camera initialization
↓
calibration
↓
validation
↓
main eye-tracking trials
```

This avoids wasting participants’ time if their device is clearly unsuitable.

---

### Where to Put Browser Check in the Timeline

Usually, put the browser-check trial at the beginning.

Example:

```js
jsPsych.run([
  browser_check,
  preload_trial,
  welcome,
  instructions,
  main_task
]);
```

For an eye-tracking experiment:

```js
jsPsych.run([
  browser_check,
  preload_trial,
  camera_instructions,
  init_camera,
  calibration_instructions,
  calibration,
  validation_instructions,
  validation,
  main_task
]);
```

This means:

```text
first check basic device/browser requirements
then load media and continue
```

---

### Browser Check vs Preloading

Browser-check and preloading solve different problems.

```text
browser-check
=
is this browser/device suitable?

preloading
=
are the media files loaded before the task?
```

Both can appear early in the timeline:

```js
jsPsych.run([
  browser_check,
  preload_trial,
  welcome,
  task
]);
```

---

### Browser Check vs Calibration

For WebGazer:

```text
browser-check
=
checks whether the participant’s browser/device seems suitable

calibration
=
teaches WebGazer how this participant’s eyes map to screen positions

validation
=
checks whether the calibration is accurate enough
```

So all three are useful.

They answer different questions.

---

### Common Mistakes

#### Mistake 1: Using the Old `exclusions` Parameter

Incorrect for jsPsych v8:

```js
const jsPsych = initJsPsych({
  exclusions: {
    min_width: 1000
  }
});
```

Correct for jsPsych v8:

```js
const browser_check = {
  type: browserCheck
};
```

The old `exclusions` parameter was removed in jsPsych v8.

---

#### Mistake 2: Forgetting to Install or Import the Plugin

Incorrect:

```js
const browser_check = {
  type: browserCheck
};
```

without:

```js
import browserCheck from "@jspsych/plugin-browser-check";
```

Correct:

```js
import browserCheck from "@jspsych/plugin-browser-check";
```

---

#### Mistake 3: Putting Browser Check Too Late

Less ideal:

```js
jsPsych.run([
  instructions,
  practice_trials,
  browser_check,
  main_task
]);
```

Better:

```js
jsPsych.run([
  browser_check,
  instructions,
  practice_trials,
  main_task
]);
```

The browser check should usually happen before participants spend time on the experiment.

---

#### Mistake 4: Using Browser Check Instead of Pilot Testing

Browser-check can exclude unsuitable devices, but it cannot guarantee high-quality data.

For WebGazer, I still need:

```text
pilot testing
camera initialization
calibration
validation
data-quality checks
clear exclusion criteria
```

---

### Practical Recommendation for My Research

For my visual world WebGazer experiment, a good early-stage workflow is:

```text
1. browser-check
2. preload images/audio
3. camera instructions
4. camera initialization
5. calibration
6. validation
7. recalibration if needed
8. main visual world trials
9. save data
```

A basic browser-check trial might require:

```text
not mobile
minimum width: 1000 px
minimum height: 700 px
```

Example:

```js
const browser_check = {
  type: browserCheck,
  inclusion_function: function(data) {
    return (
      data.mobile === false &&
      data.width >= 1000 &&
      data.height >= 700
    );
  },
  exclusion_message: function() {
    return `
      <p>This study requires a desktop or laptop computer with a sufficiently large screen.</p>
      <p>Please do not use a mobile phone or tablet.</p>
    `;
  }
};
```

This is not the final data-quality rule, but it is a useful first filter.

---

### Summary

Online participants use many different browsers and devices.

Some devices may not be suitable for a particular experiment.

In jsPsych v8, browser-based exclusion should use the browser-check plugin.

For npm + Vite:

```js
import browserCheck from "@jspsych/plugin-browser-check";
```

Use:

```js
const browser_check = {
  type: browserCheck
};
```

not the old `exclusions` parameter in `initJsPsych()`.

A practical browser-check workflow is:

```text
check device/browser early
↓
exclude unsuitable participants
↓
continue only with suitable participants
```

For WebGazer visual world experiments, browser-check is useful because the experiment may require:

```text
desktop/laptop device
sufficient screen size
stable visual layout
camera access
good browser compatibility
```



---









## 18. Automatic Progress Bar

jsPsych can show a progress bar at the top of the experiment page.

The progress bar shows how much of the experiment has been completed.

For example:

```text
beginning of experiment
progress bar almost empty

middle of experiment
progress bar about half full

end of experiment
progress bar full
```

This is useful because participants can see that they are making progress.

---

#### Important Note for My Computer Setup

My jsPsych projects use **npm + Vite**.

So I should import jsPsych and plugins like this:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";
```

The progress bar also requires the jsPsych CSS file:

```js
import "jspsych/css/jspsych.css";
```

Without this CSS file, the progress bar may not display correctly.

In npm + Vite, I should write:

```js
type: htmlKeyboardResponse
```

not:

```js
type: jsPsychHtmlKeyboardResponse
```

---

### Showing the Automatic Progress Bar

#### `show_progress_bar`

To show the progress bar, set `show_progress_bar` to `true` in `initJsPsych()`.

```js
const jsPsych = initJsPsych({
  show_progress_bar: true
});
```

This tells jsPsych:

```text
show a progress bar at the top of the experiment page
```

The progress bar automatically updates after every trial.

---

#### Complete Example: Automatic Progress Bar

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  show_progress_bar: true,
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const trial_1 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 1. Press any key to continue."
};

const trial_2 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 2. Press any key to continue."
};

const trial_3 = {
  type: htmlKeyboardResponse,
  stimulus: "Trial 3. Press any key to finish."
};

jsPsych.run([
  trial_1,
  trial_2,
  trial_3
]);
```

In this example, the progress bar updates automatically after each trial.

The rough progress is:

```text
after trial 1 → about one third complete
after trial 2 → about two thirds complete
after trial 3 → complete
```

---

### Where the Progress Bar Appears

The progress bar appears at the top of the experiment page.

It is rendered outside the main jsPsych display element.

This means:

```text
progress bar
=
page-level experiment display

trial content
=
inside the jsPsych display area
```

So even if the trial content changes, the progress bar remains at the top.

---

### Custom Progress Bar Text

#### `message_progress_bar`

By default, jsPsych shows the text:

```text
Completion Progress
```

next to the progress bar.

You can change this text with:

```js
message_progress_bar
```

Example:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  message_progress_bar: "Experiment Progress"
});
```

This displays:

```text
Experiment Progress
```

instead of:

```text
Completion Progress
```

---

#### Example: Progress Bar with Custom Text

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  show_progress_bar: true,
  message_progress_bar: "Experiment Progress",
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: "Welcome. Press any key to begin."
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This is the main trial. Press any key."
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: "Done. Press any key to finish."
};

jsPsych.run([
  welcome,
  trial,
  end
]);
```

---

#### Removing the Progress Bar Text

If you want no text next to the progress bar, use an empty string:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  message_progress_bar: ""
});
```

This shows only the progress bar.

---

### Manual Progress Bar Control

#### Why Use Manual Control?

By default, jsPsych updates the progress bar automatically after every trial.

This is usually fine for simple experiments.

However, automatic updating may not always match the participant’s real progress.

For example:

```text
some trials are very short
some trials are long
some trials are instructions
some trials are calibration trials
some trials repeat conditionally
some timeline branches may be skipped
```

In these cases, you may want to control the progress bar manually.

---

#### `jsPsych.progressBar.progress`

The progress bar value can be controlled with:

```js
jsPsych.progressBar.progress
```

This value should be between:

```text
0 and 1
```

The meaning is:

```text
0 = 0% complete
0.25 = 25% complete
0.50 = 50% complete
0.85 = 85% complete
1 = 100% complete
```

Example:

```js
jsPsych.progressBar.progress = 0.85;
```

This sets the progress bar to 85% full.

---

#### Example: Set Progress Bar After a Trial

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Almost done...",
  on_finish: function() {
    jsPsych.progressBar.progress = 0.85;
  }
};
```

This means:

```text
trial ends
↓
set progress bar to 85%
```

---

### Reading the Current Progress Bar Value

You can also read the current progress bar value.

```js
const proportion_complete = jsPsych.progressBar.progress;
```

This stores the current progress value in a variable.

For example:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press any key.",
  on_finish: function() {
    const current_progress = jsPsych.progressBar.progress;
    console.log("Current progress:", current_progress);
  }
};
```

This is useful when you want to update progress based on its current value.

---

### Turning Off Automatic Updates

#### `auto_update_progress_bar`

If you want to control the progress bar manually, you may want to disable automatic updates.

Use:

```js
auto_update_progress_bar: false
```

Example:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  auto_update_progress_bar: false
});
```

This means:

```text
show the progress bar
but do not automatically update it after every trial
```

Then you must update it yourself.

---

### Complete Example: Manual Progress Bar

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  show_progress_bar: true,
  auto_update_progress_bar: false,
  message_progress_bar: "Experiment Progress",
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const n_trials = 5;

const start = {
  type: htmlKeyboardResponse,
  stimulus: "Press any key to start!",
  on_start: function() {
    jsPsych.progressBar.progress = 0;
  }
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This is a trial!",
  on_finish: function() {
    const current_progress_bar_value = jsPsych.progressBar.progress;
    jsPsych.progressBar.progress =
      current_progress_bar_value + 1 / n_trials;
  }
};

const trials = {
  timeline: [trial],
  repetitions: n_trials
};

const done = {
  type: htmlKeyboardResponse,
  stimulus: "Done! Press any key to finish."
};

jsPsych.run([
  start,
  trials,
  done
]);
```

---

### Step-by-step Explanation of the Manual Example

#### Step 1: Show the Progress Bar but Disable Automatic Updates

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  auto_update_progress_bar: false,
  message_progress_bar: "Experiment Progress"
});
```

This means:

```text
show the progress bar
but let me control it manually
```

---

#### Step 2: Define the Number of Trials

```js
const n_trials = 5;
```

This means there are 5 main trials.

Each trial should increase the progress bar by:

```text
1 / 5 = 0.2
```

So the progress bar changes like this:

```text
after trial 1 → 0.2
after trial 2 → 0.4
after trial 3 → 0.6
after trial 4 → 0.8
after trial 5 → 1.0
```

---

#### Step 3: Set Progress to 0 at the Start

```js
const start = {
  type: htmlKeyboardResponse,
  stimulus: "Press any key to start!",
  on_start: function() {
    jsPsych.progressBar.progress = 0;
  }
};
```

This ensures the progress bar starts empty.

---

#### Step 4: Update the Progress Bar After Each Trial

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "This is a trial!",
  on_finish: function() {
    const current_progress_bar_value = jsPsych.progressBar.progress;
    jsPsych.progressBar.progress =
      current_progress_bar_value + 1 / n_trials;
  }
};
```

This means:

```text
trial ends
↓
read current progress
↓
add 1 / n_trials
↓
update progress bar
```

---

#### Step 5: Repeat the Trial

```js
const trials = {
  timeline: [trial],
  repetitions: n_trials
};
```

This repeats the trial 5 times.

---

### Automatic vs Manual Progress Bar

#### Automatic Progress Bar

Use automatic progress bar when the experiment has a simple timeline.

```js
const jsPsych = initJsPsych({
  show_progress_bar: true
});
```

This is easy and usually enough.

Good for:

```text
simple experiments
fixed number of trials
no complex conditional branches
no special progress calculation
```

---

#### Manual Progress Bar

Use manual progress bar when you want more control.

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  auto_update_progress_bar: false
});
```

Good for:

```text
long experiments
experiments with blocks
conditional timelines
eye-tracking calibration stages
practice trials that should not count as progress
manual progress by section
```

---

### Progress Bar in a WebGazer Experiment

For WebGazer experiments, manual progress control may be useful because some stages are not normal experimental trials.

For example:

```text
browser check
preloading
camera initialization
calibration
validation
recalibration
main trials
debrief
```

You may not want each of these to count equally.

A practical approach:

```text
browser check + preload = 0%
camera setup = 10%
calibration + validation = 25%
main trials = 25% to 90%
debrief = 100%
```

Example:

```js
const camera_done = {
  type: htmlKeyboardResponse,
  stimulus: "Camera setup is complete. Press any key to continue.",
  on_finish: function() {
    jsPsych.progressBar.progress = 0.10;
  }
};

const calibration_done = {
  type: htmlKeyboardResponse,
  stimulus: "Calibration is complete. Press any key to continue.",
  on_finish: function() {
    jsPsych.progressBar.progress = 0.25;
  }
};
```

This makes the progress bar more meaningful for participants.

---

### Progress Bar in a Blocked Experiment

If the experiment has blocks, you can update progress after each block.

Example:

```js
const end_block_1 = {
  type: htmlKeyboardResponse,
  stimulus: "Block 1 is complete. Press any key to continue.",
  on_finish: function() {
    jsPsych.progressBar.progress = 0.33;
  }
};

const end_block_2 = {
  type: htmlKeyboardResponse,
  stimulus: "Block 2 is complete. Press any key to continue.",
  on_finish: function() {
    jsPsych.progressBar.progress = 0.66;
  }
};

const end_block_3 = {
  type: htmlKeyboardResponse,
  stimulus: "Block 3 is complete. Press any key to finish.",
  on_finish: function() {
    jsPsych.progressBar.progress = 1.0;
  }
};
```

This approach is clear when the experiment has major sections.

---

### Common Mistakes

#### Mistake 1: Forgetting jsPsych CSS

The progress bar requires jsPsych CSS.

Incorrect:

```js
import { initJsPsych } from "jspsych";
```

Correct:

```js
import { initJsPsych } from "jspsych";
import "jspsych/css/jspsych.css";
```

---

#### Mistake 2: Setting Progress Outside the 0–1 Range

Incorrect:

```js
jsPsych.progressBar.progress = 85;
```

Correct:

```js
jsPsych.progressBar.progress = 0.85;
```

The value must be between 0 and 1.

---

#### Mistake 3: Using Manual Control but Forgetting to Disable Auto Update

If you manually control progress, use:

```js
auto_update_progress_bar: false
```

Otherwise jsPsych may also update it automatically.

---

#### Mistake 4: Forgetting to Update the Progress Bar

If automatic updates are disabled, jsPsych will not update the progress bar unless you do it.

So this:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  auto_update_progress_bar: false
});
```

requires manual updates such as:

```js
jsPsych.progressBar.progress = 0.5;
```

---

### Practical Recommendation

For beginner experiments, use automatic progress:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  message_progress_bar: "Experiment Progress"
});
```

For complex experiments, especially WebGazer experiments, consider manual progress:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  auto_update_progress_bar: false,
  message_progress_bar: "Experiment Progress"
});
```

Then update progress after meaningful sections:

```js
jsPsych.progressBar.progress = 0.25;
jsPsych.progressBar.progress = 0.50;
jsPsych.progressBar.progress = 0.75;
jsPsych.progressBar.progress = 1.00;
```

---

### Summary

jsPsych can show a progress bar at the top of the experiment page.

To enable it:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true
});
```

To customize the text:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  message_progress_bar: "Experiment Progress"
});
```

To control it manually:

```js
const jsPsych = initJsPsych({
  show_progress_bar: true,
  auto_update_progress_bar: false
});
```

Then update progress with:

```js
jsPsych.progressBar.progress = 0.85;
```

Important points:

```text
Progress value must be between 0 and 1.
The progress bar requires jspsych.css.
Automatic progress is easiest for simple experiments.
Manual progress is better for complex experiments.
```



---









## 19. Integrating with Prolific

Prolific is a participant recruitment platform for research.

When using jsPsych with Prolific, the basic integration has two main goals:

```text
1. Capture participant information from the Prolific URL
2. Send the participant back to Prolific after the experiment is complete
```

The most important Prolific variables are:

```text
PROLIFIC_PID
STUDY_ID
SESSION_ID
```

These are added to the experiment URL by Prolific.

---

#### Important Note for My Computer Setup

My jsPsych projects use **npm + Vite**.

So the code should use imports:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";
```

I should write:

```js
type: htmlKeyboardResponse
```

not:

```js
type: jsPsychHtmlKeyboardResponse
```

The experiment is loaded in `index.html` like this:

```html
<script type="module" src="./prolific_experiment.js"></script>
```

---

### Basic Prolific Workflow

The basic workflow is:

```text
participant opens Prolific study
↓
Prolific sends participant to jsPsych experiment URL
↓
URL contains participant/study/session information
↓
jsPsych reads those URL variables
↓
jsPsych saves them into experiment data
↓
participant completes experiment
↓
data are saved
↓
participant is redirected to Prolific completion URL
```

---

### URL Parameters from Prolific

When setting up a Prolific study, Prolific can append ID information to the experiment URL.

The URL may look like this:

```text
https://your-experiment-link.com/?PROLIFIC_PID=abc123&STUDY_ID=study456&SESSION_ID=session789
```

The part after `?` contains URL parameters.

For example:

```text
PROLIFIC_PID=abc123
STUDY_ID=study456
SESSION_ID=session789
```

These values identify:

```text
PROLIFIC_PID
=
the participant's Prolific ID

STUDY_ID
=
the Prolific study ID

SESSION_ID
=
the individual Prolific session ID
```

---

### Capturing Prolific IDs

jsPsych can read URL variables using:

```js
jsPsych.data.getURLVariable()
```

For Prolific, use:

```js
const subject_id = jsPsych.data.getURLVariable("PROLIFIC_PID");
const study_id = jsPsych.data.getURLVariable("STUDY_ID");
const session_id = jsPsych.data.getURLVariable("SESSION_ID");
```

Then add these values to all jsPsych data:

```js
jsPsych.data.addProperties({
  subject_id: subject_id,
  study_id: study_id,
  session_id: session_id
});
```

This means every row of experiment data will include these ID values.

---

### Complete Example: Capturing Prolific IDs

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const subject_id = jsPsych.data.getURLVariable("PROLIFIC_PID");
const study_id = jsPsych.data.getURLVariable("STUDY_ID");
const session_id = jsPsych.data.getURLVariable("SESSION_ID");

jsPsych.data.addProperties({
  subject_id: subject_id,
  study_id: study_id,
  session_id: session_id
});

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>Press any key to begin.</p>
  `
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is a simple trial.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

jsPsych.run([
  welcome,
  trial
]);
```

---

### Testing URL Variables Locally

When testing with Vite, I can add fake Prolific parameters to the local URL.

For example:

```text
http://localhost:5173/?PROLIFIC_PID=test001&STUDY_ID=study001&SESSION_ID=session001
```

Then jsPsych will read:

```text
subject_id = test001
study_id = study001
session_id = session001
```

This is useful before uploading the experiment online.

---

### Why Add Prolific IDs to jsPsych Data?

Adding Prolific IDs is important because it allows me to connect:

```text
jsPsych experiment data
+
Prolific participant record
```

This is useful for:

```text
checking who completed the task
matching payment records
excluding duplicate submissions
following up if needed
combining Prolific metadata with experiment data
```

In the data, each trial row may contain:

```json
{
  "subject_id": "test001",
  "study_id": "study001",
  "session_id": "session001",
  "trial_type": "html-keyboard-response",
  "response": "f",
  "rt": 842
}
```

---

### Completing the Experiment

At the end of a Prolific experiment, the participant must be sent back to a Prolific completion URL.

The completion URL looks like this:

```text
https://app.prolific.co/submissions/complete?cc=XXXXXXX
```

The `XXXXXXX` part is the completion code from Prolific.

In a real study, replace it with the actual completion code.

---

### Important Data-saving Warning

Before sending the participant back to Prolific, make sure the experiment data have already been saved.

The sequence should be:

```text
experiment ends
↓
save data
↓
confirm data saving is complete
↓
redirect participant to Prolific
```

Do not redirect participants before saving data.

If the redirect happens too early, the participant may leave the experiment page before the data are stored.

For local testing, `jsPsych.data.displayData()` is fine.

For real online data collection, data should be saved to a server, platform, or database before the redirect.

---

### Option 1: Participant Clicks a Completion Link

One simple method is to show a final page with a clickable Prolific completion link.

```js
const final_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>You have finished the experiment. Thank you for participating!</p>
    <p>
      <a href="https://app.prolific.co/submissions/complete?cc=XXXXXXX">
        Click here to return to Prolific and complete the study
      </a>.
    </p>
  `,
  choices: "NO_KEYS"
};
```

Here:

```js
choices: "NO_KEYS"
```

means the participant cannot continue by pressing a key.

They must click the link.

This is useful because it gives the participant a clear final action.

---

### Complete Example: Completion Link

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych();

const subject_id = jsPsych.data.getURLVariable("PROLIFIC_PID");
const study_id = jsPsych.data.getURLVariable("STUDY_ID");
const session_id = jsPsych.data.getURLVariable("SESSION_ID");

jsPsych.data.addProperties({
  subject_id: subject_id,
  study_id: study_id,
  session_id: session_id
});

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>Press any key to begin.</p>
  `
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is the main task.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

const final_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>You have finished the experiment. Thank you for participating!</p>
    <p>
      <a href="https://app.prolific.co/submissions/complete?cc=XXXXXXX">
        Click here to return to Prolific and complete the study
      </a>.
    </p>
  `,
  choices: "NO_KEYS"
};

jsPsych.run([
  welcome,
  trial,
  final_trial
]);
```

---

### Option 2: Automatically Redirect to Prolific

Another method is to automatically redirect the participant when the experiment finishes.

This can be done in `on_finish`:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    window.location.href = "https://app.prolific.co/submissions/complete?cc=XXXXXXX";
  }
});
```

This means:

```text
experiment finishes
↓
browser automatically opens Prolific completion URL
```

---

### Complete Example: Automatic Redirect

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    window.location.href = "https://app.prolific.co/submissions/complete?cc=XXXXXXX";
  }
});

const subject_id = jsPsych.data.getURLVariable("PROLIFIC_PID");
const study_id = jsPsych.data.getURLVariable("STUDY_ID");
const session_id = jsPsych.data.getURLVariable("SESSION_ID");

jsPsych.data.addProperties({
  subject_id: subject_id,
  study_id: study_id,
  session_id: session_id
});

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>Press any key to begin.</p>
  `
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is the main task.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

const end = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>The experiment is complete.</p>
    <p>Press any key to return to Prolific.</p>
  `
};

jsPsych.run([
  welcome,
  trial,
  end
]);
```

---

### Link vs Automatic Redirect

There are two common completion methods.

```text
completion link
=
participant clicks a link manually

automatic redirect
=
browser sends participant back automatically
```

A completion link is simple and transparent.

An automatic redirect is smoother for participants.

However, with automatic redirect, data saving must be handled carefully.

---

### Safer Structure for Real Experiments

For real online experiments, a safer structure is:

```text
1. collect data
2. save data to server/platform
3. only after saving is complete, redirect to Prolific
```

For example, conceptually:

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    const data = jsPsych.data.get().json();

    saveDataToServer(data, function() {
      window.location.href = "https://app.prolific.co/submissions/complete?cc=XXXXXXX";
    });
  }
});
```

This means:

```text
save data first
↓
when saving is done
↓
redirect to Prolific
```

The exact `saveDataToServer()` function depends on the hosting platform or server setup.

---

### Using Prolific IDs with Data Saving

When saving data, the Prolific IDs should already be included in the data because of:

```js
jsPsych.data.addProperties({
  subject_id: subject_id,
  study_id: study_id,
  session_id: session_id
});
```

So saved data can identify the participant.

This is especially important when many people complete the experiment.

---

### Practical Workflow for Testing

Before launching a real Prolific study, test the experiment locally.

Use a fake Prolific-style URL:

```text
http://localhost:5173/?PROLIFIC_PID=test001&STUDY_ID=study001&SESSION_ID=session001
```

Then check the data.

Make sure the data contain:

```text
subject_id
study_id
session_id
```

Also test the completion link or redirect.

For testing, you may temporarily use:

```js
jsPsych.data.displayData();
```

instead of redirecting immediately.

---

### Practical Workflow for Launching

For a real study:

```text
1. Host the jsPsych experiment online.
2. Copy the experiment URL.
3. Paste the URL into Prolific.
4. Enable Prolific URL parameters.
5. Confirm that PROLIFIC_PID, STUDY_ID, and SESSION_ID are appended.
6. Capture those variables in jsPsych.
7. Save them with jsPsych data.
8. At the end, send participant to the Prolific completion URL.
```

---

### Common Mistakes

#### Mistake 1: Forgetting to Enable URL Parameters in Prolific

If Prolific does not append URL parameters, then:

```js
jsPsych.data.getURLVariable("PROLIFIC_PID")
```

may return:

```text
null
```

So make sure Prolific is set to pass participant information through the URL.

---

#### Mistake 2: Forgetting to Add Prolific IDs to Data

Capturing the ID is not enough.

You should also add it to the data:

```js
jsPsych.data.addProperties({
  subject_id: subject_id,
  study_id: study_id,
  session_id: session_id
});
```

---

#### Mistake 3: Redirecting Before Saving Data

Incorrect:

```js
on_finish: function() {
  window.location.href = "https://app.prolific.co/submissions/complete?cc=XXXXXXX";
  saveData();
}
```

The redirect may happen before `saveData()` runs.

Better logic:

```js
on_finish: function() {
  saveData(function() {
    window.location.href = "https://app.prolific.co/submissions/complete?cc=XXXXXXX";
  });
}
```

---

#### Mistake 4: Keeping the Placeholder Completion Code

Incorrect:

```text
cc=XXXXXXX
```

for a real study.

Replace `XXXXXXX` with the actual Prolific completion code.

---

### Practical Recommendation

For early testing, use:

```js
on_finish: function() {
  jsPsych.data.displayData();
}
```

This lets me check whether Prolific IDs are included.

For real Prolific deployment, use either:

```text
a final clickable completion link
```

or:

```text
automatic redirect after data saving
```

A safe beginner option is to show a final clickable link after data have been saved.

---

### Summary

Integrating jsPsych with Prolific requires two main steps.

First, capture Prolific URL variables:

```js
const subject_id = jsPsych.data.getURLVariable("PROLIFIC_PID");
const study_id = jsPsych.data.getURLVariable("STUDY_ID");
const session_id = jsPsych.data.getURLVariable("SESSION_ID");
```

Then add them to the data:

```js
jsPsych.data.addProperties({
  subject_id: subject_id,
  study_id: study_id,
  session_id: session_id
});
```

Second, send the participant back to Prolific at the end:

```js
window.location.href = "https://app.prolific.co/submissions/complete?cc=XXXXXXX";
```

Important points:

```text
Enable Prolific URL parameters.
Save participant ID with the data.
Save all experiment data before redirecting.
Replace XXXXXXX with the real Prolific completion code.
Use npm + Vite imports and plugin names.
```











---










## 20. Integrating with Mechanical Turk

Mechanical Turk is a platform for recruiting online participants.

A common workflow is:

```text
host the jsPsych experiment online
↓
create a HIT on Mechanical Turk
↓
send workers to the experiment
↓
record worker information
↓
save experiment data
↓
let workers submit proof of completion
```

jsPsych provides some built-in tools for working with Mechanical Turk through the `jsPsych.turk` module.

---

#### Important Note for My Computer Setup

My jsPsych projects use **npm + Vite**.

So the basic experiment file should still use imports:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";
```

And I should write:

```js
type: htmlKeyboardResponse
```

not:

```js
type: jsPsychHtmlKeyboardResponse
```

However, Mechanical Turk integration is different from ordinary jsPsych trials.

It involves:

```text
URL information from Mechanical Turk
worker ID
assignment ID
HIT ID
advertisement page
submission back to Mechanical Turk
```

So it is not only a plugin issue. It also depends on how the experiment is hosted and how the Mechanical Turk HIT is created.

---

### Basic Mechanical Turk Workflow

A typical Mechanical Turk workflow looks like this:

```text
1. Host the jsPsych experiment on a web server.
2. Create a Mechanical Turk HIT.
3. Show an advertisement or start page to workers.
4. Allow workers to start only after accepting the HIT.
5. Record workerId, hitId, and assignmentId.
6. Run the jsPsych experiment.
7. Save experiment data to the server.
8. Give the worker a completion code or submit the HIT.
```

Mechanical Turk integration is usually more complicated than local testing because the experiment must communicate with both:

```text
my experiment server
+
Mechanical Turk
```

---

### Advertisement Page

Before accepting a HIT, workers can usually see a preview page.

This page is like an advertisement for the experiment.

It may include:

```text
brief study description
estimated duration
payment information
eligibility requirements
instructions to accept the HIT before beginning
```

Important point:

```text
Workers can view this page before accepting the HIT.
```

So the page should not allow them to begin the real experiment unless they have accepted the HIT.

---

### Checking Whether the HIT Has Been Accepted

jsPsych can check whether the worker is in preview mode.

The tutorial uses:

```js
const turkInfo = jsPsych.turk.turkInfo();
```

This provides information such as:

```text
previewMode
outsideTurk
workerId
hitId
assignmentId
```

The key logic is:

```text
if previewMode is true
=
the HIT has not been accepted yet

if outsideTurk is true
=
the page is being viewed outside Mechanical Turk
```

So the experiment link should only be shown when:

```text
not preview mode
and
not outside Mechanical Turk
```

---

### Example: Advertisement Page Logic

```html
<div id="experiment_link">
  You must accept the HIT to begin the experiment.
</div>

<script>
  const turkInfo = jsPsych.turk.turkInfo();

  if (!turkInfo.previewMode && !turkInfo.outsideTurk) {
    document.querySelector("#experiment_link").innerHTML = `
      <a href="experiment.html" target="_blank">
        Click here to start the experiment
      </a>
    `;
  }
</script>
```

The logic is:

```text
worker has not accepted HIT
↓
show message: You must accept the HIT

worker has accepted HIT
↓
show experiment link
```

---

#### Important Typo Note

The tutorial example contains:

```js
innerHMTL
```

This should be:

```js
innerHTML
```

Correct version:

```js
document.querySelector("#experiment_link").innerHTML = "...";
```

---

### HTTPS Requirement

Mechanical Turk advertisement pages should be served with HTTPS.

This means the page URL should begin with:

```text
https://
```

not:

```text
http://
```

HTTPS usually requires an SSL certificate on the server.

This matters because Mechanical Turk and modern browsers expect secure pages for online studies.

---

### Getting Mechanical Turk Worker Information

Every Mechanical Turk worker has a unique worker ID.

jsPsych can get the worker information with:

```js
const turkInfo = jsPsych.turk.turkInfo();
```

Then access:

```js
const worker_id = turkInfo.workerId;
const hit_id = turkInfo.hitId;
const assignment_id = turkInfo.assignmentId;
```

These values identify:

```text
workerId
=
the worker's unique Mechanical Turk ID

hitId
=
the HIT ID

assignmentId
=
the worker's assignment ID for this HIT
```

---

### Adding Worker Information to jsPsych Data

After getting the worker information, add it to the jsPsych data:

```js
jsPsych.data.addProperties({
  worker_id: worker_id,
  hit_id: hit_id,
  assignment_id: assignment_id
});
```

This means every row of jsPsych data will include the worker information.

This is useful for:

```text
tracking participants
checking duplicate participation
matching saved experiment data to Mechanical Turk records
tracking dropouts
approving or rejecting work
```

---

### Complete npm + Vite Example: Recording Worker Information

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const turkInfo = jsPsych.turk.turkInfo();

const worker_id = turkInfo.workerId;
const hit_id = turkInfo.hitId;
const assignment_id = turkInfo.assignmentId;

jsPsych.data.addProperties({
  worker_id: worker_id,
  hit_id: hit_id,
  assignment_id: assignment_id
});

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>Press any key to begin.</p>
  `
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is the main task.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

jsPsych.run([
  welcome,
  trial
]);
```

---

### Why Record the Worker ID?

Recording the worker ID is useful because it allows the researcher to identify who participated.

For example, I may need to know:

```text
Did this worker already complete this experiment?
Did this worker complete a related experiment before?
Did this worker drop out?
Does the saved data match a Mechanical Turk submission?
```

Mechanical Turk has some built-in tools for preventing repeat participation, but saving worker IDs gives the researcher more control.

---

### Tracking Dropouts

Recording the worker ID at the start of the experiment is useful for tracking dropouts.

For example:

```text
worker starts experiment
↓
worker ID is saved early
↓
worker closes the page before finishing
↓
researcher can still know who started but did not complete
```

This requires saving data early or saving worker information to a server.

For local testing, `jsPsych.data.displayData()` is enough.

For real studies, data need to be saved to a server or research platform.

---

### Submitting Results to Mechanical Turk

If using the Mechanical Turk `ExternalQuestion` template, participants need a way to indicate that they completed the task.

One common method is:

```text
participant completes jsPsych experiment
↓
experiment gives participant a completion code
↓
participant enters code on Mechanical Turk page
↓
worker submits HIT
```

---

### Completion Code Page

A simple Mechanical Turk submission page may contain:

```html
<p>Enter the code you were given:</p>

<input type="text" id="code">

<button onclick="sendData();">
  Submit HIT
</button>

<script>
  function sendData() {
    jsPsych.turk.submitToTurk({
      code: document.getElementById("code").value
    });
  }
</script>
```

This means:

```text
worker enters completion code
↓
worker clicks Submit HIT
↓
code is submitted to Mechanical Turk
```

The researcher can then view the submitted code in the Mechanical Turk interface.

---

### Completion Code in the jsPsych Experiment

At the end of the jsPsych experiment, I can show a completion code.

Example:

```js
const completion_code = "ABC123";

const final_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>You have completed the experiment.</p>
    <p>Your completion code is:</p>
    <h2>${completion_code}</h2>
    <p>Please copy this code and paste it into the Mechanical Turk page.</p>
  `,
  choices: "NO_KEYS"
};
```

The participant cannot continue past this page because:

```js
choices: "NO_KEYS"
```

They must copy the code and return to Mechanical Turk.

---

### Complete Example: Showing a Completion Code

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const turkInfo = jsPsych.turk.turkInfo();

jsPsych.data.addProperties({
  worker_id: turkInfo.workerId,
  hit_id: turkInfo.hitId,
  assignment_id: turkInfo.assignmentId
});

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Welcome to the experiment.</p>
    <p>Press any key to begin.</p>
  `
};

const task = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is the main task.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

const final_trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>You have completed the experiment.</p>
    <p>Your completion code is:</p>
    <h2>ABC123</h2>
    <p>Please copy this code and paste it into the Mechanical Turk page.</p>
  `,
  choices: "NO_KEYS"
};

jsPsych.run([
  welcome,
  task,
  final_trial
]);
```

---

### Data Saving Before Completion

For real studies, data must be saved before the worker submits the HIT.

The safe workflow is:

```text
experiment ends
↓
save data to server
↓
show completion code
↓
worker submits code to Mechanical Turk
```

If the completion code is shown before the data are saved, the worker may leave before the researcher receives the data.

---

### Conceptual Data-saving Flow

```js
const jsPsych = initJsPsych({
  on_finish: function() {
    const data = jsPsych.data.get().json();

    saveDataToServer(data, function() {
      // after data saving is complete,
      // show completion code or redirect
    });
  }
});
```

The exact `saveDataToServer()` function depends on the server or platform used to host the experiment.

---

### Mechanical Turk vs Prolific

Mechanical Turk and Prolific have similar integration needs, but the details differ.

Both require:

```text
participant identification
data saving
completion confirmation
```

Prolific commonly uses:

```text
PROLIFIC_PID
STUDY_ID
SESSION_ID
completion URL
```

Mechanical Turk commonly uses:

```text
workerId
hitId
assignmentId
completion code or submitToTurk
```

So the general principle is similar:

```text
identify participant
↓
save ID with data
↓
confirm completion
```

---

### Advertisement Page vs Experiment Page

It is useful to distinguish two pages.

```text
advertisement page
=
shown inside Mechanical Turk before or after accepting the HIT

experiment page
=
actual jsPsych experiment, often opened in a new tab/window
```

The advertisement page may contain:

```text
study description
accept-HIT reminder
experiment start link
completion code input
submit button
```

The experiment page contains:

```text
actual jsPsych task
instructions
trials
surveys
completion code
```

---

### Practical Mechanical Turk Setup

A practical setup may look like this:

```text
Mechanical Turk HIT page
↓
shows advertisement and start link
↓
worker accepts HIT
↓
worker clicks start link
↓
jsPsych experiment opens
↓
worker completes experiment
↓
experiment shows completion code
↓
worker returns to MTurk page
↓
worker enters code and submits HIT
```

---

### Common Mistakes

#### Mistake 1: Allowing Workers to Start Before Accepting the HIT

The advertisement page should check whether the HIT has been accepted.

If not accepted, show:

```text
You must accept the HIT to begin the experiment.
```

Only show the start link after acceptance.

---

#### Mistake 2: Forgetting to Record Worker ID

Do not only collect responses.

Also save:

```text
worker_id
hit_id
assignment_id
```

This helps identify data and manage submissions.

---

#### Mistake 3: Showing Completion Code Before Data Are Saved

The completion code should appear after the data have been saved.

Otherwise, the worker may submit the HIT but the experiment data may be missing.

---

#### Mistake 4: Using `innerHMTL`

Incorrect:

```js
innerHMTL
```

Correct:

```js
innerHTML
```

---

#### Mistake 5: Expecting jsPsych to Manage All MTurk Tasks

jsPsych can help with MTurk integration, but it is not a full Mechanical Turk management system.

It does not fully handle:

```text
posting HITs
managing large batches
approving/rejecting workers automatically
advanced MTurk API workflows
```

For more complete MTurk management, researchers often use other tools or server-side systems.

---

### Practical Recommendation

For a beginner-friendly jsPsych + Mechanical Turk setup, use this workflow:

```text
1. Host experiment online with HTTPS.
2. Create an MTurk HIT with an advertisement page.
3. Show experiment link only after HIT acceptance.
4. Record workerId, hitId, and assignmentId.
5. Save jsPsych data to a server.
6. Show a completion code at the end.
7. Ask the worker to enter the code on MTurk.
```

For my own research, Prolific may be simpler if the experiment only needs participant IDs and completion URLs.

Mechanical Turk is possible, but it requires careful setup of the advertisement page, worker IDs, completion codes, and server-side data saving.

---

### Summary

Integrating jsPsych with Mechanical Turk requires:

```text
advertisement/start page
worker identification
data saving
completion confirmation
```

Use:

```js
const turkInfo = jsPsych.turk.turkInfo();
```

to get:

```js
turkInfo.workerId
turkInfo.hitId
turkInfo.assignmentId
```

Then add these values to the jsPsych data:

```js
jsPsych.data.addProperties({
  worker_id: turkInfo.workerId,
  hit_id: turkInfo.hitId,
  assignment_id: turkInfo.assignmentId
});
```

At the end, give the participant a completion code or use:

```js
jsPsych.turk.submitToTurk({
  code: document.getElementById("code").value
});
```

Important points:

```text
Use HTTPS.
Do not let workers start before accepting the HIT.
Record worker ID early.
Save data before showing completion code.
Use npm + Vite plugin names for ordinary jsPsych trials.
```





---













## 21. Browser and Device Support

jsPsych experiments run in web browsers.

This means the participant’s browser and device can affect whether the experiment works correctly.

For online experiments, participants may use different:

```text
browsers
operating systems
screen sizes
devices
input methods
```

So it is important to know which browsers and devices are suitable for a jsPsych experiment.

---

#### Important Note for My Computer Setup

My jsPsych projects use **npm + Vite**.

This affects how I write code, but it does not remove the need to test browsers and devices.

A normal experiment still begins with imports like this:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";
```

And I run the experiment locally with:

```bash
npm run dev
```

Then I test it in a browser such as Chrome or Firefox.

For online deployment, I should test the hosted version of the experiment, not only the local Vite version.

---

### Supported Desktop and Laptop Browsers

jsPsych supports recent versions of four major desktop and laptop browsers:

```text
Chrome
Firefox
Safari
Edge
```

This means jsPsych is expected to work in these browsers.

If an experiment does not work as expected in one of these browsers, it may be a bug, a browser-specific issue, or an issue in my experiment code.

For my own testing, I should at least test the experiment in:

```text
Chrome
Firefox
```

If participants may use Mac computers, I should also test:

```text
Safari
```

If participants may use Windows computers, I should also test:

```text
Edge
```

---

### Unsupported Browsers

Some browsers are not officially supported.

Examples include:

```text
Internet Explorer
Opera
other less common browsers
```

The experiment may still work in these browsers, but jsPsych does not officially test them.

So if I allow participants to use unsupported browsers, I should test the experiment carefully.

A safer approach is to tell participants to use a supported browser.

For example:

```text
Please complete this experiment using a recent version of Chrome, Firefox, Safari, or Edge.
```

For experiments requiring accurate timing, keyboard input, fullscreen mode, audio, video, or webcam access, browser choice becomes even more important.

---

### Browser Support and Experiment Type

Different experiment types have different browser requirements.

For a simple survey:

```text
most modern browsers are probably fine
```

For a reaction-time experiment:

```text
keyboard timing and display timing matter
```

For an audio experiment:

```text
audio playback support matters
```

For a fullscreen experiment:

```text
fullscreen support matters
```

For a WebGazer eye-tracking experiment:

```text
webcam access
browser compatibility
screen size
computing power
lighting
camera quality
```

all matter.

So browser support should be considered together with the task design.

---

### Mobile Devices

jsPsych experiments can run on mobile devices such as:

```text
smartphones
tablets
```

However, not all jsPsych experiments are suitable for mobile devices.

The main issue is input method.

Many jsPsych experiments use keyboard-response plugins, such as:

```text
html-keyboard-response
image-keyboard-response
audio-keyboard-response
```

These plugins require physical keyboard responses.

On a phone or tablet, the participant usually does not have a physical keyboard.

So keyboard-response experiments are usually not suitable for mobile devices.

---

### Keyboard-response Plugins on Mobile

A keyboard-response trial looks like this:

```js
const trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press F or J.",
  choices: ["f", "j"]
};
```

This works well on a laptop or desktop computer.

But on a mobile phone:

```text
there may be no physical keyboard
the on-screen keyboard may not appear
participants cannot easily press F or J
```

So for mobile participants, this design is problematic.

If the experiment requires key presses, I should usually exclude mobile devices.

---

### Mobile-friendly Response Options

For mobile experiments, response options should be touchscreen-friendly.

Better options include:

```text
buttons
radio buttons
checkboxes
sliders
text boxes
```

For example, instead of asking participants to press `F` or `J`, I can use buttons.

```js
import { initJsPsych } from "jspsych";
import htmlButtonResponse from "@jspsych/plugin-html-button-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const trial = {
  type: htmlButtonResponse,
  stimulus: "<p>Which option do you choose?</p>",
  choices: ["Option A", "Option B"]
};

jsPsych.run([trial]);
```

This is more suitable for touchscreen devices.

---

### Mobile Layout Issues

Even when a plugin works on mobile, the display may look different.

Possible problems include:

```text
text too small
images too small
buttons too close together
elements overlapping
page requiring scrolling
visual stimuli not centered
on-screen keyboard covering content
```

For example, a text input box on a phone may open the on-screen keyboard.

This can reduce the visible area of the page and change the layout.

So mobile compatibility requires extra testing.

---

### What to Check on Mobile

If I allow mobile participation, I should check:

```text
Are font sizes readable?
Are images large enough?
Is the page layout correct?
Are elements centered?
Do images or buttons overlap?
Are buttons large enough for finger taps?
Are response options far enough apart?
Does the on-screen keyboard cover important content?
Does the experiment work in portrait and landscape orientation?
```

This is especially important for survey studies.

---

### Mobile Browsers

Mobile browsers are more diverse than desktop browsers.

Common mobile browsers include:

```text
mobile Chrome
mobile Safari
mobile Firefox
mobile Edge
Samsung Internet
Opera Mobile
UC Browser
Dolphin
```

Because there are many mobile browsers, jsPsych does not officially support a fixed list of mobile browsers in the same way it supports major desktop browsers.

In practice, many experiments may work on mobile browsers, especially mobile versions of Chrome and Safari.

But I should not assume that a complex experiment will work correctly on all mobile browsers.

---

### Using Browser Developer Tools to Emulate Mobile Devices

Desktop browsers can emulate mobile screen sizes.

For example, in Chrome:

```text
open Developer Tools
↓
click the device toolbar icon
↓
choose a mobile device size
↓
preview the experiment layout
```

This is useful for checking:

```text
screen size
layout
font size
button size
scrolling
```

However, emulation is not perfect.

A desktop emulator cannot fully simulate:

```text
real touchscreen behavior
real mobile browser performance
real on-screen keyboard behavior
real camera behavior
mobile browser restrictions
```

So mobile emulation is useful, but real-device testing is still important.

---

### Browser and Device Checks

If an experiment requires specific features, I can check the participant’s browser/device at the beginning.

In jsPsych v8, the recommended tool is the browser-check plugin.

For npm + Vite:

```js
import browserCheck from "@jspsych/plugin-browser-check";
```

Example:

```js
const browser_check = {
  type: browserCheck,
  inclusion_function: function(data) {
    return (
      data.mobile === false &&
      data.width >= 1000 &&
      data.height >= 700
    );
  },
  exclusion_message: function() {
    return `
      <p>This experiment must be completed on a desktop or laptop computer.</p>
      <p>Please use a browser window at least 1000 pixels wide and 700 pixels tall.</p>
    `;
  }
};
```

This is useful when an experiment requires:

```text
desktop/laptop device
large screen
keyboard input
stable visual display
```

---

### Complete Example: Browser and Device Check

```js
import { initJsPsych } from "jspsych";
import browserCheck from "@jspsych/plugin-browser-check";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const browser_check = {
  type: browserCheck,
  inclusion_function: function(data) {
    const is_not_mobile = data.mobile === false;
    const wide_enough = data.width >= 1000;
    const tall_enough = data.height >= 700;

    return is_not_mobile && wide_enough && tall_enough;
  },
  exclusion_message: function() {
    return `
      <p>Sorry, your device does not meet the requirements for this experiment.</p>
      <p>Please use a desktop or laptop computer with a sufficiently large browser window.</p>
    `;
  }
};

const welcome = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>Your browser and device meet the basic requirements.</p>
    <p>Press any key to begin.</p>
  `
};

const trial = {
  type: htmlKeyboardResponse,
  stimulus: `
    <p>This is the main experiment.</p>
    <p>Press F or J.</p>
  `,
  choices: ["f", "j"]
};

jsPsych.run([
  browser_check,
  welcome,
  trial
]);
```

---

### Browser and Device Support for WebGazer

For WebGazer eye-tracking experiments, browser and device support is especially important.

A WebGazer experiment usually requires:

```text
webcam access
desktop or laptop computer
large enough screen
stable browser window
good lighting
sufficient computing power
compatible browser
```

Mobile devices are usually not ideal for WebGazer visual world experiments because:

```text
screen is small
participant may hold the device differently
camera position may vary
layout may change
head and device movement may affect gaze estimates
keyboard responses may not work
```

For my WebGazer visual world research, a good basic requirement would be:

```text
desktop or laptop only
Chrome or Firefox preferred
minimum screen/browser size
webcam permission required
calibration and validation required
```

---

### Browser Support and Fullscreen Mode

Fullscreen behavior may differ across browsers.

One important issue:

```text
Safari does not support keyboard input when the browser is in fullscreen mode.
```

So for keyboard-based fullscreen experiments, Safari may be problematic.

If my experiment uses fullscreen and keyboard responses, I should test carefully and consider excluding browsers that do not support the required behavior.

---

### Browser Support and Audio

Audio experiments may also behave differently across browsers.

Important issues include:

```text
audio loading
audio playback timing
browser autoplay restrictions
WebAudio support
safe mode when running offline
```

For npm + Vite testing, I should run the experiment with:

```bash
npm run dev
```

rather than double-clicking `index.html`.

This avoids many problems associated with opening the experiment through `file://`.

---

### Browser Support and Visual Layout

Visual experiments need stable layout.

This is especially important for:

```text
visual world paradigms
eye-tracking experiments
reaction-time experiments with images
experiments using AOIs
```

If the browser window is too small, stimuli may:

```text
shrink
move
overlap
require scrolling
appear outside the visible screen
```

This can affect both participant behavior and data interpretation.

For AOI-based WebGazer experiments, unstable layout is especially problematic because AOI boundaries depend on screen position.

---

### Practical Recommendation for My Research

For my visual world WebGazer experiment, I should probably require:

```text
desktop or laptop computer
recent Chrome or Firefox
minimum browser width
minimum browser height
webcam access
no mobile devices
```

A participant instruction might say:

```text
Please complete this experiment on a desktop or laptop computer using Chrome or Firefox. 
Do not use a phone or tablet. 
Please make sure your browser window is large enough and your webcam is working.
```

A browser-check trial should appear at the beginning:

```text
browser check
↓
preload media
↓
camera setup
↓
calibration
↓
validation
↓
main experiment
```

---

### Common Mistakes

#### Mistake 1: Assuming All Browsers Work the Same

Different browsers may handle:

```text
keyboard input
fullscreen
audio
video
webcam access
timing
layout
```

slightly differently.

Always test the experiment in the browsers participants are allowed to use.

---

#### Mistake 2: Using Keyboard Responses for Mobile Participants

Keyboard-response plugins are not suitable for most mobile devices.

If mobile participation is allowed, use touchscreen-friendly responses such as buttons.

---

#### Mistake 3: Ignoring Screen Size

Small screens can change the layout.

For visual experiments, screen size should be checked carefully.

---

#### Mistake 4: Only Testing in Local Development

Testing with:

```bash
npm run dev
```

is useful, but I should also test the hosted version.

The online version may behave differently because of:

```text
server configuration
HTTPS
media loading
browser permissions
camera access
data saving
```

---

#### Mistake 5: Allowing Mobile for WebGazer Visual World Tasks

Mobile devices are usually not ideal for WebGazer visual world experiments.

The data quality and layout may be unstable.

---

### Summary

jsPsych supports recent versions of major desktop browsers:

```text
Chrome
Firefox
Safari
Edge
```

Unsupported browsers may work, but they are not officially tested.

Mobile devices can run some jsPsych experiments, especially surveys and button-based tasks, but they are not suitable for all experiments.

Keyboard-response plugins usually require desktop or laptop computers.

For mobile-compatible experiments, use touchscreen-friendly responses and test layout carefully.

For my WebGazer visual world research, the safest approach is:

```text
desktop/laptop only
supported modern browser
large enough screen
webcam access
browser-check at the start
calibration and validation before eye-tracking trials
```








---










## 22. Timing Accuracy

Timing accuracy is important for experiments that depend on:

```text
stimulus display duration
stimulus onset timing
reaction time measurement
stimulus onset asynchrony
```

For many jsPsych experiments, timing accuracy is good enough.

However, browser-based timing is not exactly the same as timing in dedicated desktop experimental software.

So the practical question is:

```text
How accurate does my experiment need to be?
```

---

#### Important Note for My Computer Setup

My jsPsych projects use **npm + Vite**.

So the code should use import statements:

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";
```

And I should write:

```js
type: htmlKeyboardResponse
```

not:

```js
type: jsPsychHtmlKeyboardResponse
```

Running with Vite:

```bash
npm run dev
```

is better than opening `index.html` directly, especially when the experiment includes media files.

---

### Display Timing

Display timing refers to how accurately the browser shows a stimulus for the intended duration.

For example:

```js
const fixation = {
  type: htmlKeyboardResponse,
  stimulus: "+",
  choices: "NO_KEYS",
  trial_duration: 500
};
```

This means:

```text
show the fixation cross for 500 ms
```

In practice, the actual display duration may differ slightly.

This is because browsers do not control the graphics hardware as directly as specialized desktop experimental software.

---

### Frame-based Timing

Most screens refresh at about 60 Hz.

That means the screen updates about once every:

```text
16.67 ms
```

So one frame is approximately:

```text
17 ms
```

Two frames are approximately:

```text
33 ms
```

The tutorial notes that if a one- or two-frame difference matters for an experiment, then JavaScript-based experiments require extra care.

This is especially relevant for experiments where very precise display durations are critical.

---

### Example: Display Duration

Suppose I write:

```js
const stimulus_trial = {
  type: htmlKeyboardResponse,
  stimulus: "TARGET",
  choices: "NO_KEYS",
  trial_duration: 100
};
```

The intended duration is:

```text
100 ms
```

But because browser display timing depends on screen refresh and browser scheduling, the actual duration may be slightly different.

For many behavioral experiments, this small difference may not matter.

For highly controlled psychophysics experiments, it may matter.

---

### Response Time Measurement

Response time measurement refers to how accurately jsPsych records when a participant responds.

For example:

```js
const rt_trial = {
  type: htmlKeyboardResponse,
  stimulus: "Press F as quickly as possible.",
  choices: ["f"]
};
```

The data will include:

```text
rt
```

where `rt` means reaction time in milliseconds.

Example data:

```json
{
  "response": "f",
  "rt": 542
}
```

This means the participant pressed `f` after approximately 542 ms.

---

### jsPsych Reaction Time Accuracy

The tutorial notes that response time measurements in jsPsych and JavaScript are generally comparable to those from standard lab software such as Psychophysics Toolbox and E-Prime.

However, browser-based response times may be slightly longer.

The difference is often around:

```text
10–40 ms longer
```

But the variance is similar.

This means jsPsych can be suitable for many reaction-time experiments, especially when the main question depends on differences between conditions rather than exact absolute RT values.

---

### Display Timing vs Response Timing

It is useful to distinguish:

```text
display timing
=
when and how long the stimulus appears

response timing
=
when the participant’s response is recorded
```

Browser-based experiments usually have stronger concerns about display timing than response timing.

In simple terms:

```text
response timing is usually quite good
display timing needs more caution
```

---

### When jsPsych Timing Is Usually Acceptable

jsPsych timing is usually acceptable for experiments such as:

```text
self-paced reading
acceptability judgment tasks
lexical decision tasks
simple reaction-time tasks
survey plus RT tasks
visual world tasks with relatively long display windows
many online behavioral experiments
```

For these studies, small timing variation is usually not fatal.

For example, if a trial lasts several seconds, a 17–33 ms display difference is usually not a major problem.

---

### When Extra Caution Is Needed

Extra caution is needed for experiments where timing must be extremely precise.

Examples include:

```text
brief masked priming
very short stimulus presentation
psychophysics
precise stimulus onset asynchrony
rapid serial visual presentation
experiments where one frame matters
```

For example, if a prime is intended to appear for only:

```text
33 ms
```

then a one-frame difference is very important.

In that case, ordinary jsPsych timing may not be enough without special tools and careful testing.

---

### Psychophysics Plugin

For experiments that require highly accurate display timing, the tutorial recommends the `jspsych-psychophysics` plugin developed by Daiichiro Kuroki.

This plugin is designed for psychophysical experiments requiring more accurate control over:

```text
display duration
stimulus onset
stimulus onset asynchrony
```

The cited paper is:

```text
Kuroki, D. (2021). 
A new jsPsych plugin for psychophysics, providing accurate display duration and stimulus onset asynchrony. 
Behavior Research Methods, 53, 301–310.
```

So if my experiment requires high-precision visual timing, I should look into the psychophysics plugin.

---

### Practical Meaning for My Research

For my likely jsPsych research, timing needs depend on the task.

For an acceptability judgment task:

```text
timing accuracy is usually not the main issue
```

For a visual world paradigm:

```text
timing matters, but stimuli are often displayed for longer periods
```

For WebGazer eye tracking:

```text
gaze timing, stimulus timing, and audio timing all matter
but WebGazer itself is also limited by webcam sampling and browser/device performance
```

For very brief visual presentation:

```text
ordinary jsPsych timing may need special validation
```

So for my WebGazer visual world work, the biggest concerns may be:

```text
stable stimulus layout
audio timing
gaze sampling rate
calibration quality
browser/device differences
```

rather than millisecond-level visual display control.

---

### Timing and Online Experiments

Online participants use different devices.

This can affect timing because participants may have different:

```text
browsers
screen refresh rates
keyboard hardware
computer speeds
background processes
internet connections
audio devices
```

Therefore, online timing is usually less controlled than lab timing.

This does not mean online experiments are invalid.

It means the researcher should design the experiment with realistic timing expectations.

---

### Practical Design Advice

For online jsPsych experiments, good timing practice includes:

```text
avoid extremely brief display durations unless necessary
preload images/audio/video
use supported browsers
avoid mobile devices for keyboard RT tasks
test the experiment on target browsers
pilot the hosted version
record browser/device information
use browser-check when needed
```

For example, if the task uses images, preload them:

```js
import preload from "@jspsych/plugin-preload";

const preload_trial = {
  type: preload,
  images: [
    "img/target.png",
    "img/competitor.png"
  ]
};
```

This helps reduce delays when images first appear.

---

### Example: Simple RT Trial

```js
import { initJsPsych } from "jspsych";
import htmlKeyboardResponse from "@jspsych/plugin-html-keyboard-response";
import "jspsych/css/jspsych.css";

const jsPsych = initJsPsych({
  on_finish: function() {
    jsPsych.data.displayData();
  }
});

const fixation = {
  type: htmlKeyboardResponse,
  stimulus: '<div style="font-size:60px;">+</div>',
  choices: "NO_KEYS",
  trial_duration: 500
};

const target = {
  type: htmlKeyboardResponse,
  stimulus: '<div style="font-size:60px;">X</div>',
  choices: ["f"],
  data: {
    task: "reaction_time"
  }
};

jsPsych.run([
  fixation,
  target
]);
```

This records the participant’s response time to the target.

The output data will include:

```text
rt
response
trial_type
time_elapsed
```

---

### Example: Random Inter-trial Interval

Random timing is common in reaction-time tasks.

```js
const fixation = {
  type: htmlKeyboardResponse,
  stimulus: '<div style="font-size:60px;">+</div>',
  choices: "NO_KEYS",
  trial_duration: function() {
    return jsPsych.randomization.sampleWithoutReplacement(
      [500, 750, 1000, 1250, 1500],
      1
    )[0];
  }
};
```

This means:

```text
show fixation for a randomly selected duration
```

Possible durations:

```text
500 ms
750 ms
1000 ms
1250 ms
1500 ms
```

This is useful for reducing anticipatory responses.

---

### Timing and Preloading

Preloading is important for timing.

Without preloading:

```text
trial starts
↓
browser loads image/audio
↓
stimulus appears late
↓
reaction time may be inaccurate
```

With preloading:

```text
media are already loaded
↓
stimulus appears more quickly
↓
timing is more reliable
```

So for media-based tasks, preload files before the main trials.

Example:

```js
const preload_trial = {
  type: preload,
  images: [
    "img/blue.png",
    "img/orange.png"
  ],
  audio: [
    "audio/sentence1.mp3",
    "audio/sentence2.mp3"
  ]
};
```

---

### Timing and Browser Choice

Different browsers may behave slightly differently.

Supported desktop browsers include:

```text
Chrome
Firefox
Safari
Edge
```

But for timing-sensitive experiments, it may be better to restrict participants to one or two tested browsers.

For example:

```text
Please use Chrome or Firefox on a desktop or laptop computer.
```

Then test the experiment carefully in those browsers.

---

### Timing and Mobile Devices

Mobile devices are usually less suitable for precise reaction-time experiments.

Reasons include:

```text
no physical keyboard
touchscreen response timing differs from keyboard timing
screen size varies
on-screen keyboard may appear
browser behavior may differ
background apps may affect performance
```

For keyboard RT experiments, desktop or laptop participants are usually better.

---

### Timing and WebGazer

For WebGazer experiments, timing accuracy has additional issues.

WebGazer gaze samples depend on:

```text
webcam frame rate
lighting
face position
device performance
browser performance
calibration quality
```

So even if jsPsych timing is good, gaze data quality may vary.

In WebGazer visual world experiments, it is useful to record and inspect:

```text
validation accuracy
samples per second
browser/device information
fullscreen exits or focus losses
```

---

### Common Mistakes

#### Mistake 1: Assuming Browser Timing Is Identical to Lab Software

Browser timing can be good, but it is not identical to specialized desktop experimental software.

For experiments where one frame matters, extra validation is needed.

---

#### Mistake 2: Using Very Brief Stimuli Without Testing

If a stimulus appears for only a few frames, test carefully.

For example:

```text
16 ms
33 ms
50 ms
```

These durations are highly sensitive to frame timing.

---

#### Mistake 3: Forgetting to Preload Media

Media loading delays can harm timing.

Always preload images, audio, and videos when they are used as stimuli.

---

#### Mistake 4: Testing Only Locally

Local testing with:

```bash
npm run dev
```

is useful, but the hosted experiment should also be tested.

Online hosting may introduce different media loading and permission behavior.

---

#### Mistake 5: Ignoring Device Differences

Online participants may use different hardware.

This can affect:

```text
display timing
keyboard response timing
audio playback
WebGazer sampling
```

Browser/device checks and pilot testing are important.

---

### Practical Recommendation

For most ordinary behavioral experiments, jsPsych timing is suitable.

For my likely research tasks:

```text
acceptability judgments
self-paced tasks
simple RT tasks
visual world tasks
survey + response tasks
```

jsPsych timing is generally acceptable if the experiment is designed carefully.

For very precise psychophysics tasks, consider:

```text
jspsych-psychophysics plugin
strict browser requirements
careful pilot testing
hardware validation
```

For WebGazer visual world research, focus especially on:

```text
preloading media
stable AOI layout
browser/device restrictions
calibration and validation
gaze sampling rate
recording interaction data
pilot testing
```

---

### Summary

jsPsych can be used for research that depends on response time measurement and display timing.

The general conclusion is:

```text
For most purposes, yes.
For extremely precise display timing, be careful.
```

Response time measurements in jsPsych are generally comparable to standard lab software, although they may be slightly longer.

Display timing in browsers is less directly controlled than in desktop experimental software.

A one- or two-frame difference means approximately:

```text
17–33 ms
```

If this matters for the experiment, use more specialized methods, such as the psychophysics plugin, and test carefully.

Good timing practice includes:

```text
preload media
avoid unnecessary very brief stimuli
test in target browsers
avoid mobile devices for keyboard RT
record browser/device information
pilot the hosted experiment
```