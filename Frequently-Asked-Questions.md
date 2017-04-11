I hope you'll find your answer here, but if not please raise an Issue marking it as a 'question' and I'll aim to answer it.

# Unsatisfied ConnectionFactory dependency
> `Unsatisfied dependencies for type ConnectionFactory with qualifiers @Default`

Ensure you have a broker instance (e.g. `io.cito:artemis`) as part of your Maven/Gradle dependencies.