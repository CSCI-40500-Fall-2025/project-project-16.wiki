### A description of your project’s learning component. How does it work? How does it enhance users’ experience?

The learning component for this assignment is using the K-means algorithm. K-means is an unsupervised machine learning algorithm. It's used to group data points into groups based on similarity. It learns patterns from the data itself. In the context of the project, the data points are the artists that the users vote on. Each artist is represented by a simple numerical feature, which is the number of times they have won a vote. 

The algorithm works by choosing a K random cluster center (aka a centroid). From there, you assign each artist to the nearest centroid based on the feature. From there, you update the centroid to the average position of the assigned artists. The last two steps are repeated until the cluster stabilizes. After the cluster is complete, the program can identify groups of artists that reflect the user's preference. This will enhance the user experience, as users will receive personalized recommendations. Instead of the top-voted artists, clustering allows the app to suggest a broader set of artists. 

### A description of how you integrated the component into your existing application.

The K-means clustering component is integrated as a new endpoint. /cluster/from_votes. After the user has completed a series of voting rounds (e.g., 20-30 votes), the frontend will then send their vote history as JSON to this endpoint. 

This program was integrated into our 'rankings' page. On this page, users can rank different artists against each other. Going back to the previous point, the more we add to our artists, the better the clusters are. This is also a very lightweight integration, which complements the existing ELO-based ranking system; it doesn't interfere with its calculation. 

### Any challenges you faced.

One of the main challenges was dealing with the limitations of the Deezer API. There aren't any numerical features on it that are suitable for clustering, so we had to create a simple numeric vector that is based on vote counts. We have also not worked with that much machine learning, but we have had familiarity with the K-means cluster as it's very prevalent in linear algebra; this was one of the few times we actually implemented it. Another challenge is the small sample size of around 20-30 votes per person; typically, we would grow this more. 

### A self-assessment on how well it performs.

The clustering component works well for small datasets and produces a reasonable approximation of the user's preferences. It's also a very lightweight component, and it integrates smoothly with the existing Flask app. This also provides quick computations, which is good for real-time user interactions. The limitations of this are that it relies only on the vote count, which can miss the finer distinctions. For example, if in the comparison they have an artist they have never known about vs an artist they do not like but they know, they are more likely to pick the artist they dislike just because they know what their music is. K-means is, in general, a strong algorithm, but because we are sending in little data, this makes it worse, as there is less data to work with. 

### Plans to enhance the component.
To enhance the component, we are going to bring in more features. For example, adding genre tags & such to the artists, which can add a new layer of depth as we can group based on genre & artists. We may also track user taste evolution over time in order to refine these clusters and update recommendations as preferences change. Also, perhaps integrating the ELO rankings, which may reflect the user preference better. Of course, we will optimize the K-means for large datasets as we need to handle hundreds of thousands of votes. Ultimately, the next steps would be to feed in as much data as possible, instead of just 20 wins & losses, maybe tracking a few hundred. Or having a feature where the K-means dynamically changes as the user has more votes in, so in real time, they can pretty much see their preferences change. 