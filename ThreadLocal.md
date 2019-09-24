```java
Entry {
	Object value
	Entry(ThreadLocal k, Object v) {
		value=v;
	}
	
}
```

```java
ThreadLocalMap{
	Entry[] table;

	 ThreadLocalMap(ThreadLocal<?> firstKey, Object firstValue) {
            table = new Entry[INITIAL_CAPACITY];
            int i = firstKey.threadLocalHashCode & (INITIAL_CAPACITY - 1);
            table[i] = new Entry(firstKey, firstValue);
            size = 1;
            setThreshold(INITIAL_CAPACITY);
    }
	
	private void set(ThreadLocal<?> key, Object value) {

		// We don't use a fast path as with get() because it is at
		// least as common to use set() to create new entries as
		// it is to replace existing ones, in which case, a fast
		// path would fail more often than not.

		Entry[] tab = table;
		int len = tab.length;
		int i = key.threadLocalHashCode & (len-1);

		for (Entry e = tab[i];
			 e != null;
			 e = tab[i = nextIndex(i, len)]) {
			ThreadLocal<?> k = e.get();

			if (k == key) {
				e.value = value;
				return;
			}

			if (k == null) {
				replaceStaleEntry(key, value, i);
				return;
			}
		}

		tab[i] = new Entry(key, value);
		int sz = ++size;
		if (!cleanSomeSlots(i, sz) && sz >= threshold)
			rehash();
	}	
}
```

```java
Thread {
	ThreadLocalMap threadLocals;
}
```

```java
ThradLocal {

	ThreadLocalMap getMap(Thread t) {
        return t.threadLocals;
    }
    
	public void set(T value) {
        Thread t = Thread.currentThread();
        ThreadLocalMap map = getMap(t);
        if (map != null)
            map.set(this, value);
        else
            createMap(t, value);
    }
	
	void createMap(Thread t, T firstValue) {
        t.threadLocals = new ThreadLocalMap(this, firstValue);
    }

}
```

代码：
```java

public static void main(String[] args) {
	ThreadLocal<String> threadLocal1 = new ThreadLocal<>();
	ThreadLocal<Integer> threadLocal2 = new ThreadLocal<>();
	threadLocal1.set("123");
	threadLocal2.set(213142);
	System.out.println();
}
```

分析：
```
Thread t = Thread.currentThread(); // main
ThreadLocalMap threadLocals = t.threadLocals();
ThreadLocalMap.put(threadLocal1, "123")
ThreadLocalMap.put(threadLocal2, 213142)
```