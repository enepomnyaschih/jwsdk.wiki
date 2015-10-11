[<< jWidget SDK documentation](jWidget-SDK-documentation)

In release mode, jWidget SDK performs preprocessing of special meta tags `<jwdebug></jwdebug>` in your JS code. This feature is useful for debugging purposes.

Assume you have the next JS code:

	function sgn(x) {
		return (x > 0) ? 1 : (x < 0) ? -1 : 0;
	}

This function never throws an exception. However, if you pass a non-numeric argument there, it returns a result which makes no sense. To make code safer, you decide to add an assertion:

	function sgn(x) {
		if (typeof x !== "number") {
			throw new Error("number expected");
		}
		return (x > 0) ? 1 : (x < 0) ? -1 : 0;
	}

At the other hand, you can't add assertions everywhere, because they may slow down your code. In development environment, it is OK, but it should be smart to remove the assertions in production. jWidget SDK has a solution for you:

	function sgn(x) {
		// <jwdebug>
		if (typeof x !== "number") {
			throw new Error("number expected");
		}
		// </jwdebug>
		return (x > 0) ? 1 : (x < 0) ? -1 : 0;
	}

jWidget SDK removes the assertion in release build:

	function sgn(a){return(a>0)?1:(a<0)?-1:0};
