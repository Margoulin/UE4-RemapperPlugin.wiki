APlayerController's InitPlayerInputSystem is not overridable in blueprint, but can be done in C++.
In this function, it's possible to construct a Custom UPlayerInput class instead of the regular one.

In the sample project, MPlayerController will create a MPlayerInput class, that will look for custom settings, and will apply it directly.