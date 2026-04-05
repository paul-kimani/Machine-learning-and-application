Before anything don't forget to copy the train data to a variable to avoid tampering with it.
`housing = strat_train_set.copy()`

On creating a scatter plot of  the districts based on latitude and longitude this is what we have:

![[Pasted image 20260405092247.png]]
We can adjust alpha in the function to see where the data is intensely populated.

`housing.plot(kind="scatter", x="longitude", y="latitude", alpha=0.1)`

![[Pasted image 20260405092555.png]]

Now we can look at the housing prices around.
The prices are represented by colours, with low prices having blue and high prices having red colors
![[Pasted image 20260405131914.png]]
Here we understand that houses fetch higher prices by being closer to the ocean(atleast most of them.)