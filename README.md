# Documentation

Stuff to note that may be usefull when going through the stuff.


1. The BP_PoorFella is the guy that can be dismembered
2. The most important variable is the one that contains the names and the health data of each bone. Its a map of names and int's that dictate how much health per bone and name.
3. As of right now the body parts will be detached and simulate physics on them however they are still stretching due to the way the model was built for UE5. Make sure to coordinate with your artists about making the Mesh split from the get go in order to be properly broken
4. The system was teaked a little bit but the main source from where it was built is this video here [Click here :D](https://youtu.be/Nt7r2OD8pUQ)
5. I left in the implementation a debug that specifies the health of the bone after being hit as well as certain usefull info about how the dismemberment is going.
6. It is highly advised to manage the shooting bullets with Raycasting since it will be way easier to more accuretly do the dismemberment.
7. Be mindfull of the fact that the capsule collider and the Skeletal Mesh Collider (or just mesh collider) are different types of collider and get hit differently by different stuff so be mindfull about that stuff.
8. Let me know if u run into any questions and Ill be happy to help :D!

   See you in space cowboy...
     MJF
