# What is a Vector ???

A vector is a 1d array (yes a single flat array without any kind of nesting or multiple levels) of numbers where each number represents a feature of an object.
![[Pasted image 20261201190434.png]]


	**All vectors are not vector embeddings** 

Number of dimensions = Number of features 

![[Pasted image 20261201191018.png]]
![[Pasted image 20261201191100.png]]![[Pasted image 20261201191141.png]]

**The concepts we learn for lower dimensions can also be applied for or to n-dimensions**.

![[Pasted image 20261201191726.png]]

# What are similarity metrics ???

![[Pasted image 20261201191847.png]]

# Types of similarity metrics

There are 2 types 

1. **Cosine similarity** - Cosine similarity compares vectors based on direction not size (size is ignored). Small angle means more in same direction and large angle means are farther direction. Values ranges between -1 to 1. 0 implies not related. Heavily used in Recommendation systems and RAG pipelines.
2. **Euclidean Distance** - Euclidean Distance measures the **straight-line geometric distance** between two points in vector space—combining both **direction** and **magnitude (length)**. Value from 0 to Infinity. 0 implies identical and larger value means more dis-similar


![[Pasted image 20261201192305.png]]![[Pasted image 20261201192502.png]]![[Pasted image 20261201192738.png]]


![[Pasted image 20261201193114.png]]
![[Pasted image 20261201194220.png]]