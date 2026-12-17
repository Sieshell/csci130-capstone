# Sierra Rettig
## CSCI 130: Week 8 Capstone: Complete Quantitative AI System

### Combined Results (Weeks 7 and 8, Best to Worst)

| Model | Features Used | Test MAE |
| :--- | :--- | :--- |
| Linear Regression (Day-of-Week) | Day + Weekday flags | 4.95 |
| Neural Network (Bigger 128/64) | Day + Weekday flags | 5.21 |
| Neural Network (Original 32/16) | Day + Weekday flags | 5.24 |
| Persistence ("tomorrow equals today") | Previous day value | 13.32 |
| Mean Baseline | None | 13.48 |
| Linear Regression (Time alone) | Day number only | 13.57 |
| Median Baseline | None | 14.96 |
| Neural Network (Starved 32/16) | Day number only | 15.57 |

---

### Part 2.2: Why no activation function on the final layer?
Every classifier we built earlier ended in `softmax` because classifiers predict discrete categories and need output values that act as probabilities summing to 1. This capstone is a **regression** problem where we are predicting a continuous numeric quantity. Leaving the final `layers.Dense(1)` layer with no activation function (a linear output) lets the network output any real number without squashing or bounding the prediction.

### Part 3.1: What happened when the network got bigger?
Increasing the hidden layers from 32/16 to 128/64 gave the model roughly four times the capacity, and the test MAE barely changed (moving from 5.24 to 5.21). With only 300 training rows and 8 simple features, a much larger network has far more parameters than the small dataset needs. That tiny 0.03 difference is just random noise rather than a real improvement, and on small data extra capacity mostly risks overfitting noise instead of learning a better underlying pattern.

### Part 3.2: What happened when we starved the network?
When the seven weekday columns were dropped and the network only saw the scaled day number, the test MAE jumped all the way up to 15.57. This is right in line with (and even slightly worse than) the Part 1 linear regression on time alone (13.57). Without the day-of-week flags, neither model has any way to detect the weekly cycle, so both perform poorly.

---

### Part 4: The Verdict

#### 4.1 Did the neural network win?
Looking honestly at the scoreboard, the neural network did not win. The simple linear regression model with day-of-week features from Part 1 came in first with a test MAE of 4.95, beating both the 32/16 neural network (5.24) and the larger 128/64 neural network (5.21). Even though the gap is only about a quarter of a point, the extra complexity and training time of the neural network did not buy any better accuracy. On a clean, small dataset like this, a straight line with the right inputs outperforms a neural network.

#### 4.2 What actually made the difference?
The numbers make it completely clear that what I fed the model mattered far more than which model I chose. Moving from a linear model to a neural network barely moved the needle when both had the weekday features (4.95 vs. 5.24). By contrast, removing the weekday features caused the neural network's error to skyrocket from 5.24 up to 15.57, which is worse than every baseline except guessing poorly. Feature engineering was the real breakthrough here, not model complexity. On a real project, this means I should spend most of my time understanding the data, looking for hidden cycles or domain signals, and building informative features before reaching for heavier, more complicated algorithms.

#### 4.3 When would you reach for the network?
Comparing this capstone to the CNN in Assignment 5 highlights the exact boundary where neural networks become worth the effort. In Assignment 5, we worked with high-dimensional, unstructured image data where writing manual rules or simple features to describe edges, shapes, and textures is nearly impossible. A neural network shines there because it can automatically learn those spatial patterns straight from raw pixels. In this Week 8 capstone, however, we have a small tabular dataset with only 300 training rows and 8 structured numbers driven by a straightforward weekly pattern. When the data is small, tabular, and well-understood, a simple statistical model is faster, easier to explain, and just as accurate.
