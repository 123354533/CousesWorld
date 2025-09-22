# CousesWorld
#java project for freshers on CoursesWorld
package javacodes1;
import java.util.Scanner;
public class Project1 {
	public static void main(String[] args) {
		Scanner sc=new Scanner(System.in);
		System.out.println("*****COURSES WORLD*****");
		System.out.println("========list of courses :========"); 
		// show menu	
		System.out.println("1.JAVA");
		System.out.println("2.PYTHON");
		System.out.println("3.C");
		System.out.println("4.UI/UX");
		System.out.println("5.DATA  SCIENCE");
		System.out.println("6.MACHINE LEARNING");
		System.out.println("7.C++");
		System.out.println();
		System.out.println("Please enter in capital letters:");
		System.out.println();
		System.out.println("enter your course name:");
		String courses= sc.nextLine();
		boolean presentcourse=true;
		switch(courses) {
		case "JAVA":
			System.out.println(courses+" ♨️ "+": Thank you");
			break;
			case "PYTHON":
				System.out.println(courses+" 🐍 "+": Thank you");
				break;
				case "C":
					System.out.println(courses+" ©️ "+": Thank you");
					break;
					case "UI/UX":
						System.out.println(courses+" ⌨ "+": Thank you");
						break;
						case "DATA SCIENCE":
							System.out.println(courses+" 📊 "+": Thank you");
							break;
							case "MACHINE LEARNING":
								System.out.println(courses+" 🤖 "+": Thank you");
								break;
								case "C++":
									System.out.println(courses+" C++ "+": Thank you");
									break;
									default:
										System.out.println("Thank you for visiting");
										presentcourse=false;
										break;
		}
		if(presentcourse) {
			
		System.out.println();
		System.out.println("Let's Start the Process....!");
		System.out.println();
		System.out.println("_________Registration Form___________");
		System.out.println();
		System.out.println("Enter FullName :");
		String name=sc.nextLine();
		System.out.println("Enter phno: ");
		long ph= Long.parseLong(sc.nextLine());
		System.out.println("Enter mail id : ");
		String mid =sc.nextLine();
		System.out.println("Enter course name again: ");
		String sub= sc.nextLine();	
		System.out.println("Thank you for registering...!");
		System.out.println();
		System.out.println("NAME: "+ name);
		System.out.println("PHNO: "+ ph);
		System.out.println("MAILID: "+ mid);
		System.out.println("COURSE: "+ sub);
		}
		
	}
}

	





