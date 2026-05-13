import React from "react";
import LessonCards from "./LessonCards";
import { FaArrowRightLong } from "react-icons/fa6";
import "../styles/allInOne.css";

export default function AllInOne() {
  return (
    <section className="aio">
      <div className="aio__container">
  
        <div className="aio__content">
          <h2 className="aio__title">
            An{" "}
            <span className="aio__highlight">
              all-in-one
              <img src="/vect1.png" alt="" className="aio__underline" />
            </span>{" "}
            app that makes it easier
          </h2>
          <p className="aio_description">
            Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eaque possimus harum sapiente! Adipisci, voluptas similique? Eum?
          </p>

          <ul className="aio__list">
            <li className="aio__list-item">
              <span className="aio__check">✓</span>
              <span>Get and organize records of assignments submission</span>
            </li>

            <li className="aio__list-item">
              <span className="aio__check">✓</span>
              <span>Built-in video calling & screen sharing</span>
            </li>

            <li className="aio__list-item">
              <span className="aio__check">✓</span>
              <span>AI-powered grading and feedback system</span>
            </li>
          </ul>

          <button className="aio__cta">
            <span>Find more about the app</span>
            <FaArrowRightLong />
          </button>
        </div>

        <LessonCards />
      </div>
    </section>
  );
}
