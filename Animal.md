package JavaOOP.HW.HW.Lessons3_4.LittleDog;

import java.util.ArrayList;

public class Animal {
    private final ArrayList<LittleDog> littleDogs=new ArrayList();
    private  final ArrayList<Dog > dogs = new ArrayList();

    public void add(Dog dog){
        dogs.add(dog);
    }
    public void add(LittleDog littleDog){
        littleDogs.add(littleDog);
    }
    public ArrayList<Dog> getDogs() {
        return dogs;
    }
    public ArrayList<LittleDog> getLittleDogs() {
        return littleDogs;

    }
}

