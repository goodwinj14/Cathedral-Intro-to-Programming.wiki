import java.util.ArrayList;
import java.util.Arrays;
import java.util.Random;

public class Driver {



	public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<String>(Arrays.asList("Jack","Madeleine Brodeur","Diego Ocasio","Aurora Gatch","Caroline Peyser","Hara Schwartz","Tobias Heller","Oscar Wein","Sophia Wyse","Carter Boyce","Dylan","Peter","Lila","Lola Rustin","Bob"));

	/*ArrayList<String> names = new ArrayList<String>(Arrays.asList("Maxi","Zach Rose","Ariana Kromm", "William Stout","Stella Good","Zoe Brown","Dalyn Booker","Alex Leddy","Zach","Maxi","Anna Jordan","Cristina Toro","Jake Blaustein","Sabine", "Max Alston","Jayden Alejandro","Stefan Inderbitzin"));*/

	Random rand = new Random();
	int GroupSize = 4;
	for(int i = 1; names.size()>0;i++){
		System.out.println("Group " + i);
		for (int j = 0; j < GroupSize; j++) {
			if(names.size()>0){
				int temp = rand.nextInt(names.size());
				System.out.print(names.get(temp)+"; ");
				names.remove(temp);
			}
		}
	System.out.println("");
	System.out.println("");
	}
}

}
