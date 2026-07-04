# My meshes are not collidable!
* Check the mesh itself and see if "Read/Write" is enabled, if not then enable it, if the mesh still isn't collidable then make sure the instance has a "Mesh Collider" Component, further more if bullets and physics stuff go through your mesh make sure it is set on the "World" Layer

# My custom music cuts off instantly
* Presumably playlist problems inside your Wwwise Project

# I don't see AddressableDCCSPool
* Your Director API is out of date

# My stage sends me into the stage pool the stage is in instead of advancing
* Your scene isn't registered to the progression, to fix this have R2API.Stages in your project and in your code have "R2API.StageRegistration.RegisterSceneDefToNormalProgression(YourSceneDef)"

# I can't find "Scene Object Toggle Group"
* Reimport the RoR2.dll inside Packages > Risk of Rain 2