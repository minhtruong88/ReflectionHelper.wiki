Welcome to the ReflectionHelper wiki!
Reflection Extension is a c# library that simplify the usage for set and retrieve the value of a property in an object. Example:

    class Test
    {
        public int ID
        {
            get;
            set;
        }

        public string Name
        {
            get;
            set;
        }

        public override string ToString()
        {
            return ID + "_" + Name;
        }
     }

    Test t = new Test();
    t = t.Set_Property("id", 1);
    Object obj = t.Get_Property("id");