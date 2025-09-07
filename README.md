# Frontend Mentor - Time tracking dashboard

![Design preview for the Time tracking dashboard coding challenge](./preview.jpg)

## Welcome! 👋

Thanks for checking out this front-end coding challenge.

[Frontend Mentor](https://www.frontendmentor.io) challenges help you improve your coding skills by building realistic projects.

**To do this challenge, you need a basic understanding of HTML, CSS and JavaScript.**

## The challenge

Your challenge is to build out this dashboard and get it looking as close to the design as possible.

You can use any tools you like to help you complete the challenge. So if you've got something you'd like to practice, feel free to give it a go.

If you would like to practice working with JSON data, we provide a local `data.json` file for the activities. This means you'll be able to pull the data from there instead of using the content in the `.html` file.

Your users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page
- Switch between viewing Daily, Weekly, and Monthly stats

Want some support on the challenge? [Join our community](https://www.frontendmentor.io/community) and ask questions in the **#help** channel.

### Expected behaviour

- The text for the previous period's time should change based on the active timeframe. For Daily, it should read "Yesterday" e.g "Yesterday - 2hrs". For Weekly, it should read "Last Week" e.g. "Last Week - 32hrs". For monthly, it should read "Last Month" e.g. "Last Month - 19hrs".

## Where to find everything

Your task is to build out the project to the designs inside the `/design` folder. You will find both a mobile and a desktop version of the design.

The designs are in JPG static format. Using JPGs will mean that you'll need to use your best judgment for styles such as `font-size`, `padding` and `margin`.

If you would like the Figma design file to gain experience using professional tools and build more accurate projects faster, you can [subscribe as a PRO member](https://www.frontendmentor.io/pro).

You will find all the required assets in the `/images` folder. The assets are already optimized.

There is also a `style-guide.md` file containing the information you'll need, such as color palette and fonts.

## Building your project

Feel free to use any workflow that you feel comfortable with. Below is a suggested process, but do not feel like you need to follow these steps:

1. Initialize your project as a public repository on [GitHub](https://github.com/). Creating a repo will make it easier to share your code with the community if you need help. If you're not sure how to do this, [have a read-through of this Try Git resource](https://try.github.io/).
2. Configure your repository to publish your code to a web address. This will also be useful if you need some help during a challenge as you can share the URL for your project with your repo URL. There are a number of ways to do this, and we provide some recommendations below.
3. Look through the designs to start planning out how you'll tackle the project. This step is crucial to help you think ahead for CSS classes to create reusable styles.
4. Before adding any styles, structure your content with HTML. Writing your HTML first can help focus your attention on creating well-structured content.
5. Write out the base styles for your project, including general content styles, such as `font-family` and `font-size`.
6. Start adding styles to the top of the page and work down. Only move on to the next section once you're happy you've completed the area you're working on.

## Deploying your project

As mentioned above, there are many ways to host your project for free. Our recommended hosts are:

- [GitHub Pages](https://pages.github.com/)
- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)

You can host your site using one of these solutions or any of our other trusted providers. [Read more about our recommended and trusted hosts](https://medium.com/frontend-mentor/frontend-mentor-trusted-hosting-providers-bf000dfebe).

## Create a custom `README.md`

We strongly recommend overwriting this `README.md` with a custom one. We've provided a template inside the [`README-template.md`](./README-template.md) file in this starter code.

The template provides a guide for what to add. A custom `README` will help you explain your project and reflect on your learnings. Please feel free to edit our template as much as you like.

Once you've added your information to the template, delete this file and rename the `README-template.md` file to `README.md`. That will make it show up as your repository's README file.

## Submitting your solution

Submit your solution on the platform for the rest of the community to see. Follow our ["Complete guide to submitting solutions"](https://medium.com/frontend-mentor/a-complete-guide-to-submitting-solutions-on-frontend-mentor-ac6384162248) for tips on how to do this.

Remember, if you're looking for feedback on your solution, be sure to ask questions when submitting it. The more specific and detailed you are with your questions, the higher the chance you'll get valuable feedback from the community.

## Sharing your solution

There are multiple places you can share your solution:

1. Share your solution page in the **#finished-projects** channel of the [community](https://www.frontendmentor.io/community).
2. Tweet [@frontendmentor](https://twitter.com/frontendmentor) and mention **@frontendmentor**, including the repo and live URLs in the tweet. We'd love to take a look at what you've built and help share it around.
3. Share your solution on other social channels like LinkedIn.
4. Blog about your experience building your project. Writing about your workflow, technical choices, and talking through your code is a brilliant way to reinforce what you've learned. Great platforms to write on are [dev.to](https://dev.to/), [Hashnode](https://hashnode.com/), and [CodeNewbie](https://community.codenewbie.org/).

We provide templates to help you share your solution once you've submitted it on the platform. Please do edit them and include specific questions when you're looking for feedback.

The more specific you are with your questions the more likely it is that another member of the community will give you feedback.

## Got feedback for us?

We love receiving feedback! We're always looking to improve our challenges and our platform. So if you have anything you'd like to mention, please email hi@frontendmentor.io.

This challenge is completely free. Please share it with anyone who will find it useful for practice.

**Have fun building!** 🚀

**Instead of using negative margin which will effect to height, use absolute, relative** 🚀

<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Absolute Positioning for Icons</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
      .card-container {
        position: relative; /* Creates positioning context */
        height: 200px; /* Equal heights - no complex CSS needed! */
      }

      .card-icon {
        position: absolute;
        top: -10px; /* Fine-tune positioning */
        right: 20px;
        z-index: 20;
      }

      .card-content {
        position: relative;
        z-index: 10;
        height: 100%;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        /* NO NEGATIVE MARGINS NEEDED! */
      }
    </style>

  </head>
  <body class="bg-[#0E1323] p-8">
    <div class="mx-auto grid max-w-4xl grid-cols-3 gap-6">
      <!-- Work Card - Clean structure, no negative margins -->
      <div class="card-container overflow-hidden rounded-xl">
        <!-- Background color header -->
        <div class="h-12 rounded-t-xl bg-[#FF8B64]"></div>

        <!-- Icon positioned absolutely -->
        <div class="card-icon">
          <svg width="40" height="40" viewBox="0 0 79 79" xmlns="http://www.w3.org/2000/svg">
            <path d="m18.687 10.43 15.464 30.906c.31.682.743 1.322 1.3 1.88.558.557 1.198.99 1.714 1.217L68.237 59.98 52.484 75.732a8.025 8.025 0 0 1-11.355 0L2.934 37.538a8.025 8.025 0 0 1 0-11.356L18.687 10.43Z" fill="#fff" opacity="0.8" />
          </svg>
        </div>

        <!-- Content - no negative margins needed -->
        <div class="card-content rounded-b-xl bg-[#1C204B] p-6">
          <div>
            <div class="mb-4 flex items-center justify-between">
              <h2 class="text-lg font-medium text-white">Work</h2>
              <button class="text-white/50 hover:text-white">
                <svg width="21" height="5" xmlns="http://www.w3.org/2000/svg">
                  <path d="M2.5 0a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5Zm8 0a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5Zm8 0a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5Z" fill="currentColor" />
                </svg>
              </button>
            </div>
          </div>
          <div>
            <h3 class="mb-2 text-4xl font-light text-white">32hrs</h3>
            <p class="text-white/60">Last Week - 36hrs</p>
          </div>
        </div>
      </div>

      <!-- Play Card -->
      <div class="card-container overflow-hidden rounded-xl">
        <div class="h-12 rounded-t-xl bg-[#55C2E6]"></div>

        <div class="card-icon">
          <svg width="40" height="40" viewBox="0 0 76 77" xmlns="http://www.w3.org/2000/svg">
            <path d="m60.91 71.846 12.314-19.892c3.317-5.36 3.78-13.818-2.31-19.908l-26.36-26.36c-4.457-4.457-12.586-6.843-19.908-2.31L4.753 15.69c-5.4 3.343-6.275 10.854-1.779 15.35a7.773 7.773 0 0 0 7.346 2.035l7.783-1.945a3.947 3.947 0 0 1 3.731 1.033l22.604 22.684c.492.492.772 1.186.772 1.897v.001" fill="#fff" opacity="0.8" />
          </svg>
        </div>

        <div class="card-content rounded-b-xl bg-[#1C204B] p-6">
          <div>
            <div class="mb-4 flex items-center justify-between">
              <h2 class="text-lg font-medium text-white">Play</h2>
              <button class="text-white/50 hover:text-white">⋯</button>
            </div>
          </div>
          <div>
            <h3 class="mb-2 text-4xl font-light text-white">10hrs</h3>
            <p class="text-white/60">Last Week - 8hrs</p>
          </div>
        </div>
      </div>

      <!-- Study Card -->
      <div class="card-container overflow-hidden rounded-xl">
        <div class="h-12 rounded-t-xl bg-[#FF5E7D]"></div>

        <div class="card-icon" style="top: -5px;">
          <!-- Custom positioning per icon -->
          <svg width="40" height="40" viewBox="0 0 79 79" xmlns="http://www.w3.org/2000/svg">
            <path d="M33.227 1.495a1.87 1.87 0 0 1 3.546 0l2.705 9.152a1.87 1.87 0 0 0 1.248 1.249l9.152 2.704a1.87 1.87 0 0 1 0 3.546l-9.152 2.705a1.87 1.87 0 0 0-1.248 1.248l-2.705 9.152a1.87 1.87 0 0 1-3.546 0l-2.705-9.152a1.87 1.87 0 0 0-1.248-1.248l-9.152-2.705a1.87 1.87 0 0 1 0-3.546l9.152-2.704a1.87 1.87 0 0 0 1.248-1.249l2.705-9.152Z" fill="#fff" opacity="0.8" />
          </svg>
        </div>

        <div class="card-content rounded-b-xl bg-[#1C204B] p-6">
          <div>
            <div class="mb-4 flex items-center justify-between">
              <h2 class="text-lg font-medium text-white">Study</h2>
              <button class="text-white/50 hover:text-white">⋯</button>
            </div>
          </div>
          <div>
            <h3 class="mb-2 text-4xl font-light text-white">4hrs</h3>
            <p class="text-white/60">Last Week - 7hrs</p>
          </div>
        </div>
      </div>

      <!-- Exercise Card -->
      <div class="card-container overflow-hidden rounded-xl">
        <div class="h-12 rounded-t-xl bg-[#4BCF82]"></div>

        <div class="card-icon" style="top: 0px;">
          <!-- No overlap needed -->
          <svg width="40" height="40" viewBox="0 0 81 55" xmlns="http://www.w3.org/2000/svg">
            <path d="m33.357.579 16.447.426c.33.009.645.144.88.38l9.953 9.953a4.946 4.946 0 0 1 1.451 3.311l.514 12.87c.02.503.433.895.937.894l9.595-.05a4.438 4.438 0 0 1 4.437 4.43v.26c0 1.164-.453 2.259-1.277 3.082" fill="#fff" opacity="0.8" />
          </svg>
        </div>

        <div class="card-content rounded-b-xl bg-[#1C204B] p-6">
          <div>
            <div class="mb-4 flex items-center justify-between">
              <h2 class="text-lg font-medium text-white">Exercise</h2>
              <button class="text-white/50 hover:text-white">⋯</button>
            </div>
          </div>
          <div>
            <h3 class="mb-2 text-4xl font-light text-white">4hrs</h3>
            <p class="text-white/60">Last Week - 5hrs</p>
          </div>
        </div>
      </div>

      <!-- Social Card -->
      <div class="card-container overflow-hidden rounded-xl">
        <div class="h-12 rounded-t-xl bg-[#7335D2]"></div>

        <div class="card-icon" style="top: -15px;">
          <!-- More overlap for this icon -->
          <svg width="40" height="50" viewBox="0 0 75 100" xmlns="http://www.w3.org/2000/svg">
            <g fill="#fff" opacity="0.8">
              <path d="M45.834 46.627c4.78 4.78 13.1 5.754 19.257-.403 5.2-5.199 5.198-13.657 0-18.855L47.151 9.428C42.335 4.614 34.02 3.7 27.892 9.83c-4.701 4.7-5.151 12.066-1.352 17.277l-6.265 6.265" />
            </g>
          </svg>
        </div>

        <div class="card-content rounded-b-xl bg-[#1C204B] p-6">
          <div>
            <div class="mb-4 flex items-center justify-between">
              <h2 class="text-lg font-medium text-white">Social</h2>
              <button class="text-white/50 hover:text-white">⋯</button>
            </div>
          </div>
          <div>
            <h3 class="mb-2 text-4xl font-light text-white">5hrs</h3>
            <p class="text-white/60">Last Week - 10hrs</p>
          </div>
        </div>
      </div>

      <!-- Self Care Card -->
      <div class="card-container overflow-hidden rounded-xl">
        <div class="h-12 rounded-t-xl bg-[#F1C75B]"></div>

        <div class="card-icon" style="top: -8px;">
          <svg width="40" height="40" viewBox="0 0 67 67" xmlns="http://www.w3.org/2000/svg">
            <path d="M.918 50.848c.114 1.723.232 3.5.346 5.336l.003.038.448 6.038c.06.81.412 1.536.951 2.075.54.54 1.266.892 2.075.952l6.038.447.038.003c12.086.755 21.237 1.231 28.95.484" fill="#fff" opacity="0.8" />
          </svg>
        </div>

        <div class="card-content rounded-b-xl bg-[#1C204B] p-6">
          <div>
            <div class="mb-4 flex items-center justify-between">
              <h2 class="text-lg font-medium text-white">Self Care</h2>
              <button class="text-white/50 hover:text-white">⋯</button>
            </div>
          </div>
          <div>
            <h3 class="mb-2 text-4xl font-light text-white">2hrs</h3>
            <p class="text-white/60">Last Week - 2hrs</p>
          </div>
        </div>
      </div>
    </div>

    <div class="mt-12 space-y-2 text-center text-white">
      <h3 class="text-xl font-medium">✅ Why Absolute Positioning is Better:</h3>
      <div class="mt-4 grid grid-cols-2 gap-4 text-sm">
        <div class="rounded bg-green-900/30 p-3">
          <h4 class="font-medium text-green-400">Absolute Positioning</h4>
          <p>• Equal heights automatically</p>
          <p>• No complex margin calculations</p>
          <p>• Each icon positioned independently</p>
          <p>• Clean, predictable layout</p>
        </div>
        <div class="rounded bg-red-900/30 p-3">
          <h4 class="font-medium text-red-400">Negative Margins</h4>
          <p>• Creates unequal heights</p>
          <p>• Hard to maintain different values</p>
          <p>• Icons affect layout flow</p>
          <p>• Requires additional fixes</p>
        </div>
      </div>
    </div>

  </body>
</html>
